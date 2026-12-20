# Architettura — LED Panel Experiment

## Visione d'insieme

Il sistema è organizzato in layer (Presentazione, API, Agente AI, Orchestrazione, Dati e contenuti, Hardware)
che comunicano in modo asincrono tramite lo stato condiviso del `Player`.

![Architettura logica a layer](docs/architettura.png)

*Schema logico (sorgente: [docs/architettura.png](docs/architettura.png)). Sotto, la vista di dettaglio in ASCII.*

```
┌─────────────────────────────────────────────────────┐
│              CLIENT (Browser / App)                 │
│  Web UI (:8080, HTTPS)   Agent UI (:8080/agent)     │
│  click bottoni           testo + voce               │
└────────────┬──────────────────────┬─────────────────┘
             │ REST JSON            │ REST JSON
             ▼                      ▼
┌─────────────────────────────────────────────────────┐
│              RASPBERRY PI  (led01)                  │
│                                                     │
│  ┌─────────────────────────────────────────────┐    │
│  │           Flask  web/server.py              │    │
│  │  /api/scene  /api/text  /api/agent/chat …   │    │
│  └──────────────┬──────────────────────────────┘    │
│                 │                                   │
│  ┌──────────────▼──────────────────────────────┐    │
│  │        AgentManager  content/agent_manager  │    │
│  │  interpreta NL → chiama LLM → attiva scena  │    │
│  └──────┬────────────────────────┬─────────────┘    │
│         │ boto3                  │ HTTP              │
│         ▼                        ▼                  │
│   AWS Bedrock               Ollama server           │
│   Nova Micro                llama3.2                │
│   (cloud)                   (LAN / on-premise)      │
│                                                     │
│  ┌──────────────────────────────────────────────┐   │
│  │           Player  controller/player.py       │   │
│  │  stato corrente + build_scene() + audio      │   │
│  │  protetto da threading.Lock                  │   │
│  └──────────────────┬───────────────────────────┘   │
│                     │ 30 FPS (thread principale)     │
│  ┌──────────────────▼───────────────────────────┐   │
│  │        MatrixManager  controller/matrix      │   │
│  │  RGBMatrix / FrameCanvas / simulatore PNG    │   │
│  └──────────────────────────────────────────────┘   │
│                                                     │
│  ┌──────────────────────────────────────────────┐   │
│  │        AudioManager  controller/audio        │   │
│  │  paplay via PulseAudio → BT A2DP soundbar    │   │
│  └──────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────┘
```

---

## Threading model

Il progetto usa il thread principale (rendering), un thread Flask e tre thread daemon dei provider dati.

```
Processo principale (sudo python3 app.py)
│
├── Thread principale — loop di rendering
│     Player.run_forever()  →  30 FPS
│     MatrixManager.push_frame(PIL.Image)
│     Unico thread che tocca l'hardware GPIO
│
├── Thread Flask (daemon)
│     Risponde alle richieste HTTP
│     Modifica Player._current_scene via Lock
│     Non tocca mai l'hardware direttamente
│
├── Thread WeatherProvider (daemon)
│     Aggiorna previsioni meteo ogni 30 min
│     Scrive solo sulla propria cache interna
│
├── Thread StockProvider (daemon)
│     Aggiorna quotazioni ogni 2 min
│     Yahoo Finance, nessuna API key
│
└── Thread CVEProvider (daemon)
      Aggiorna NVD CVE ogni 30 min  (finestra 24h, max 100 voci)
      Aggiorna CISA KEV ogni 30 min (max 200 voci, ordinate per data)
      NVD_API_KEY opzionale (senza key: 5 req/30 s)
```

La comunicazione tra Flask e il loop di rendering avviene **solo** tramite
`Player._lock` (threading.Lock). Non ci sono race condition sull'hardware
perché solo il thread principale legge da `_current_scene`.

---

## Layer Agent LLM

```
Browser /agent
    │
    │  POST /api/agent/chat
    │  { "message": "metti pac-man", "backend": "bedrock" }
    ▼
Flask → AgentManager.chat(message)
    │
    ├── backend = "bedrock"
    │     boto3.client("bedrock-runtime")
    │     client.converse(
    │       modelId = "amazon.nova-micro-v1:0"
    │       toolConfig → activate_scene(scene, params)
    │     )
    │     response → toolUse.input.scene = "pacman"
    │
    └── backend = "ollama"
          HTTP POST http://<OLLAMA_SERVER>:11434/api/chat
          model = "llama3.2"
          tools → activate_scene(scene, params)
          response → message.tool_calls[0].function.arguments
    │
    ▼
AgentManager._activate(scene, params)
    │
    ▼
Player.show_scene(scene, params)   ←  stesso path della Web UI manuale
```

### Configurazione backend

| Variabile env | Default | Descrizione |
|---|---|---|
| `AGENT_BACKEND` | `ollama` | Backend attivo al boot (`bedrock` \| `ollama`) |
| `AWS_DEFAULT_REGION` | `eu-central-1` | Regione AWS per Bedrock (Francoforte) |
| `AGENT_BEDROCK_MODEL` | `eu.amazon.nova-micro-v1:0` | Model ID Bedrock (inference profile EU) |
| `OLLAMA_URL` | `http://192.100.1.211:11434` | URL del server Ollama (LAN) |
| `AGENT_OLLAMA_MODEL` | `llama3.2` | Modello Ollama |
| `AWS_ACCESS_KEY_ID` / `AWS_SECRET_ACCESS_KEY` / `AWS_SESSION_TOKEN` | — | Credenziali AWS (alternativa a `~/.aws/credentials`; il token serve solo con credenziali temporanee) |
| `NVD_API_KEY` | — | Opzionale, alza il rate limit dell'API NVD |

**Esempio con Ollama su server remoto:**
```bash
OLLAMA_URL=http://192.168.1.50:11434 sudo -E python3 app.py
```

Le variabili possono essere definite anche in `agent.conf` (nella cartella di lavoro): `app.py` lo carica
all'avvio **prima** di importare `config.py`; le variabili d'ambiente hanno la precedenza sul file.
I default effettivi sono quelli di `config.py` (vedi tabella sopra) e sono usati da `web/server.py` per creare l'`AgentManager`.

Il Pi fa solo le chiamate HTTP — l'inferenza LLM avviene interamente sul server remoto o su AWS.

### Tool definition

L'agente riceve un unico tool: `activate_scene`.

```json
{
  "name": "activate_scene",
  "parameters": {
    "scene": { "type": "string", "enum": ["pacman","accenture","aws",...] },
    "params": {
      "custom_text": "...",
      "city": "...",
      "folder": "...",
      "track_name": "...",
      "text": "..."
    }
  }
}
```

Il system prompt descrive le 25 scene del `_SCENE_CATALOG` (`content/agent_manager.py`; la scena `imagetext`
non è esposta all'agente) e impone al modello di chiamare sempre il tool invece di rispondere solo con testo,
seguito da una breve conferma testuale in italiano.

---

## Layer Audio

```
Player._apply_audio(scene_name)
    │
    ▼
AudioManager.play(path)      (loop continuo; path da SCENE_DEFAULT_AUDIO
    │                             oppure params["audio_track"], "" = nessun audio)
    └── subprocess (utente = SUDO_USER, altrimenti USER):
          sudo -u <utente> sh -c '
            export XDG_RUNTIME_DIR=/run/user/<uid>;
            export PULSE_RUNTIME_PATH=/run/user/<uid>/pulse;
            while true; do paplay "<path>"; done
          '

PulseAudio (user pch, uid 1000)
    └── sink: bluez_sink.23_00_00_60_E6_4B.a2dp_sink
              A2DP / Bluetooth
              Soundbar Panasonic SC-HTB200
```

### Problemi noti e soluzioni

| Problema | Causa | Soluzione |
|---|---|---|
| `br-connection-key-missing` | Chiave pairing mancante/corrotta | `bluetoothctl remove` + re-pair |
| `org.bluez.Error.Rejected` | BlueZ rifiuta autorizzazione A2DP | `bluetoothctl trust <MAC>` + `/etc/bluetooth/main.conf` → `JustWorksRepairing=always` |
| Sink `SUSPENDED`, no audio | Volume PulseAudio a 0% | `pactl set-sink-volume bluez_sink.… 80%` |
| Sink non esce da `SUSPENDED` | Profilo card non impostato | `pactl set-card-profile bluez_card.… a2dp_sink` |
| PulseAudio non si avvia | `XDG_RUNTIME_DIR` mancante | `XDG_RUNTIME_DIR=/run/user/1000 pulseaudio --start` |

### `/etc/bluetooth/main.conf` consigliato

```ini
[Policy]
AutoEnable=true
JustWorksRepairing=always
ReconnectUUIDs=0000110b-0000-1000-8000-00805f9b34fb
```

---

## Struttura asset

```
assets/
├── audio/
│   ├── accenture/          ← audio per la demo Accenture
│   ├── anthropic/
│   ├── aws/
│   ├── christmas/
│   ├── donkeykong/
│   ├── f1/
│   ├── google/
│   ├── ibm/
│   ├── imagetext/          ← audio per la demo generica ImageText
│   ├── interstellar/
│   ├── luna/
│   ├── microsoft/
│   ├── nvidia/
│   ├── pacman/
│   │   └── 03. PAC-MAN - Eating The Pac-dots.mp3
│   ├── redhat/
│   ├── slideshow/
│   ├── stocks/
│   └── weather/
│       (halloween/, easter/, epifania/, nvd/, cisa_kev/: percorsi default
│        in SCENE_DEFAULT_AUDIO, cartelle da creare se si vuole audio)
│
├── images/
│   ├── accenture/          ← logo per ogni demo branded
│   ├── anthropic/
│   ├── aws/
│   ├── google/
│   ├── ibm/
│   ├── imagetext/          ← immagini per la demo generica ImageText
│   ├── interstellar/
│   ├── luna/
│   ├── microsoft/
│   ├── nvidia/
│   ├── redhat/
│   └── slideshow/          ← immagini slideshow (era demo_img/)
│       ├── 01_tramonto.png
│       ├── 02_oceano.png
│       ├── 03_galassia.png
│       ├── calvin/
│       └── snoopy/
│
├── RollingText/
│   ├── accenture/          ← testi banner per ogni demo
│   │   └── Accenture.txt
│   ├── anthropic/
│   ├── aws/
│   ├── christmas/
│   ├── engineer/
│   ├── google/
│   ├── halloween/
│   ├── ibm/
│   ├── imagetext/          ← testi per la demo generica ImageText
│   ├── interstellar/
│   ├── luna/
│   ├── microsoft/
│   ├── nvidia/
│   └── redhat/
│
├── emoji/                  ← sprite emoji 8×8 px (fire, heart, smile, star, thumbsup)
├── fonts/                  ← font TrueType
│   ├── PressStart2P.ttf
│   └── 04B_03__.ttf
└── stocks.txt              ← ticker azionari
```

**Convenzione:** ogni demo usa esclusivamente la propria sottocartella.
La demo generica `imagetext` ha le sue cartelle in `images/imagetext/`,
`RollingText/imagetext/` e `audio/imagetext/`.

---

## Scene disponibili

| Scene name | Classe | Params |
|---|---|---|
| `pacman` | `PacmanDemoScene` | `speed` |
| `donkeykong` | `DonkeyKongDemoScene` | `speed` |
| `christmas` | `ChristmasDemoScene` | `custom_text` |
| `halloween` | `HalloweenScene` | `custom_text` |
| `easter` | `EasterScene` | `custom_text` |
| `epifania` | `EpifaniaScene` | `custom_text` |
| `pacman2` | `Pacman2DemoScene` | `speed` |
| `accenture` | `AccenturePromoScene` | `custom_text` |
| `aws` | `AwsPromoScene` | `custom_text` |
| `microsoft` | `MicrosoftPromoScene` | `custom_text` |
| `google` | `GooglePromoScene` | `custom_text` |
| `anthropic` | `AnthropicPromoScene` | `custom_text` |
| `nvidia` | `NvidiaPromoScene` | `custom_text` |
| `ibm` | `IbmPromoScene` | `custom_text` |
| `redhat` | `RedHatPromoScene` | `custom_text` |
| `interstellar` | `InterstellarScene` | `custom_text` |
| `luna` | `LunaScene` | `custom_text` |
| `f1` | `F1RaceScene` | `track_name` |
| `slideshow` | `SlideshowScene` | `folder` |
| `weather` | `WeatherScene` | via `/api/weather/city` |
| `stocks` | `StockTickerScene` | — |
| `nvd` | `NvdCveScene` | — |
| `cisa_kev` | `CisaKevScene` | — |
| `imagetext` | `ImageTextScene` | `image`, `text_file`, `color`, `speed` |
| `text` | `TextScrollScene` | `text`, `color`, `speed`, `loop` |
| `blank` | `_BlankScene` | — |

> `content/demo_agentic.py` (`AgenticsPromoScene`) è presente nel repository ma **non** è registrata in `SCENE_BUILDERS`.

---

## API REST

| Metodo | Endpoint | Descrizione |
|---|---|---|
| `GET` | `/` | Web UI controller (il server gira in HTTPS con `cert.pem`/`key.pem`) |
| `GET` | `/agent` | Web UI chatbot agente |
| `GET` | `/api/status` | Stato player (scena, playlist) |
| `POST` | `/api/text` | Testo scorrevole |
| `POST` | `/api/scene` | Avvia scena per nome |
| `POST` | `/api/playlist` | Imposta playlist |
| `POST` | `/api/playlist/stop` | Ferma playlist |
| `POST` | `/api/brightness` | Luminosità 0–100 |
| `GET` | `/api/emoji` | Lista shortcode emoji |
| `GET` | `/api/assets/images` | File in `assets/images/imagetext/` |
| `GET` | `/api/assets/texts` | File in `assets/RollingText/imagetext/` |
| `GET` | `/api/audio/<scene>` | File audio disponibili per una scena |
| `POST` | `/api/weather/city` | Imposta città meteo |
| `GET` | `/api/weather/status` | Stato provider meteo |
| `POST` | `/api/panel/blank` | Spegni pannello |
| `POST` | `/api/panel/restart` | Riavvia scena corrente |
| `POST` | `/api/agent/chat` | Invia messaggio all'agente LLM |
| `GET` / `POST` | `/api/agent/backend` | Legge / cambia backend LLM |
