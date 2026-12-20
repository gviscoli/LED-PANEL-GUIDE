# LED Panel Project

Progetto Python per pilotare 2 pannelli LED 64×32 in chain
(hardware_mapping `regular`, panel `FM6126A`) su Raspberry Pi 3, tramite la libreria
[rpi-rgb-led-matrix](https://github.com/hzeller/rpi-rgb-led-matrix).

Funzionalità:
1. Scrolling di testo con emoji inline (shortcode `:nome:`)
2. Demo animate: Pac-Man (1 e 2), Donkey Kong, F1, Interstellar, Luna, a tema (Natale, Halloween, Pasqua, Epifania), brand promo (Accenture, AWS, Google, …) e demo generica Immagine + Testo
3. Meteo (oggi + 2 giorni) via Open-Meteo, città impostabile dalla web app
4. Stock ticker live (Yahoo Finance, nessuna API key)
5. **CVE ticker cybersecurity**: NVD NIST (ultime 24h, CVSS color-coded) e CISA KEV (vulnerabilità attivamente sfruttate)
6. Slideshow immagini con effetti di transizione
7. Web app per controllare cosa viene mostrato, raggiungibile da altri dispositivi sulla rete locale
8. **Layer Agent LLM**: chatbot vocale/testuale che attiva le demo tramite linguaggio naturale (AWS Bedrock Nova Micro o Ollama llama3.2)
9. Web app servita in **HTTPS** (certificato self-signed `cert.pem`/`key.pem`, vedi sotto)

Per l'architettura completa vedi [ARCHITETTURA.md](ARCHITETTURA.md); la guida alle funzionalità è in [TUTORIAL.md](TUTORIAL.md).

![Architettura logica a layer](docs/architettura.png)

---

## Struttura del progetto

```
LED-PANEL-EXPERIMENT/
├── app.py                        # Entry point
├── config.py                     # Configurazione hardware + web + agent LLM
├── agent.conf                    # Variabili agent LLM (caricato da app.py)
├── requirements.txt
├── test_render_local.py          # Test senza hardware (salva PNG)
├── test_led_testo.py             # Test minimo: testo scorrevole sul pannello
├── docs/architettura.png         # Schema architetturale
├── ARCHITETTURA.md  TUTORIAL.md  START.md  COMANDI UTILI.MD
│
├── controller/
│   ├── matrix_manager.py         # Wrapper RGBMatrix / FrameCanvas
│   ├── player.py                 # Stato corrente + loop rendering (SCENE_BUILDERS)
│   ├── audio_manager.py          # paplay via PulseAudio
│   ├── weather_provider.py       # Thread background meteo
│   ├── stock_provider.py         # Thread background quotazioni
│   └── cve_provider.py           # Thread background NVD + CISA KEV
│
├── content/
│   ├── base.py                   # Classe astratta Scene
│   ├── text_scroll.py
│   ├── emoji_assets.py
│   ├── agent_manager.py          # Agent LLM (Bedrock + Ollama)
│   ├── demo_*.py                 # Una demo per file (incl. nvd, cisa_kev, imagetext)
│   ├── weather_scene.py
│   ├── weather_service.py
│   ├── stock_ticker_scene.py
│   └── stock_service.py
│
├── web/
│   ├── server.py                 # Flask REST API
│   ├── templates/
│   │   ├── index.html            # Web UI controller
│   │   └── agent.html            # Web UI chatbot
│   └── static/style.css
│
└── assets/
    ├── fonts/
    ├── emoji/
    ├── stocks.txt
    ├── audio/<demo>/             # Una cartella per demo
    ├── images/<demo>/            # Una cartella per demo
    └── RollingText/<demo>/       # Una cartella per demo
```

---

## Installazione sulla Raspberry Pi

### 1. Dipendenze di sistema

```bash
sudo apt-get update
sudo apt-get install -y git cmake build-essential python3-dev python3-pip
```

### 2. Compilazione binding Python rpi-rgb-led-matrix

Da febbraio 2026 la build usa scikit-build-core + cmake:

```bash
git clone https://github.com/hzeller/rpi-rgb-led-matrix.git
cd rpi-rgb-led-matrix/bindings/python
pip install --break-system-packages scikit-build-core
pip install --break-system-packages .
cd ../../..
```

Verifica:
```bash
python3 -c "from rgbmatrix import RGBMatrix; print('OK')"
```

### 3. Dipendenze Python

```bash
pip install --break-system-packages -r requirements.txt
```

`requirements.txt` include: Flask, Pillow, requests, pygame, **boto3** (per AWS Bedrock). L'audio usa `paplay` (PulseAudio), non pygame.

### 4. Font

Il progetto si aspetta `assets/fonts/PressStart2P.ttf` (è presente anche `04B_03__.ttf`).
Scaricabile gratuitamente da Google Fonts. In assenza usa il font default di Pillow.

### 5. Certificato HTTPS

`app.py` avvia Flask con `ssl_context=("cert.pem", "key.pem")`: i due file (ignorati da git) devono esistere
nella cartella di lavoro, altrimenti il server web non parte.

```bash
openssl req -x509 -newkey rsa:2048 -keyout key.pem -out cert.pem -days 365 -nodes -subj "/CN=led01"
```

---

## Esecuzione

```bash
sudo python3 app.py
# oppure, con virtualenv:
sudo /home/pch/SVILUPPO/LED-PANEL-EXPERIMENT/.venv/bin/python app.py
```

Web UI controller: `https://<ip-raspberry>:8080`  
Web UI agent: `https://<ip-raspberry>:8080/agent`

(certificato self-signed: il browser mostra un avviso la prima volta)

---

## Configurazione Agent LLM

L'agente supporta due backend selezionabili dalla UI. La configurazione si legge da variabili d'ambiente o da
`agent.conf` (le env vars hanno la precedenza); i default sono in `config.py`:

| Variabile | Default | Descrizione |
|---|---|---|
| `AGENT_BACKEND` | `ollama` | Backend attivo (`bedrock` \| `ollama`) |
| `AWS_DEFAULT_REGION` | `eu-central-1` | Regione AWS Bedrock |
| `AGENT_BEDROCK_MODEL` | `eu.amazon.nova-micro-v1:0` | Model ID |
| `OLLAMA_URL` | `http://192.100.1.211:11434` | URL server Ollama (LAN) |
| `AGENT_OLLAMA_MODEL` | `llama3.2` | Modello Ollama |
| `NVD_API_KEY` | — | Opzionale, per l'API NVD (CVE) |

Esempio con Ollama su server separato dalla LAN:
```bash
OLLAMA_URL=http://192.168.1.50:11434 sudo -E python3 app.py
```

Per Bedrock servono le credenziali AWS in `~/.aws/credentials` o come env vars
(`AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, più `AWS_SESSION_TOKEN` se temporanee), anche in `agent.conf`.

---

## Audio Bluetooth

Vedi [START.md](START.md) per la guida completa di configurazione.
Vedi [ARCHITETTURA.md](ARCHITETTURA.md) per i problemi noti e le soluzioni.

---

## Estendere il progetto

Per aggiungere una nuova demo:
1. Crea `content/demo_nomebrand.py` (estende `content.base.Scene`)
2. Crea `assets/RollingText/nomebrand/NomeBrand.txt`
3. Aggiungi il logo in `assets/images/nomebrand/`
4. Registra la scena in `SCENE_BUILDERS` (e l'audio in `SCENE_DEFAULT_AUDIO`) dentro `controller/player.py`
5. Aggiungi il bottone in `web/templates/index.html`
6. Aggiungi la scena a `_SCENE_CATALOG` in `content/agent_manager.py`: solo così sarà disponibile all'agente LLM

---

## Note tecniche

- **Double buffering**: usa `CreateFrameCanvas()` + `SwapOnVsync()` per performance ottimali su Pi 3
- **drop_privileges = False**: tutti gli asset vengono caricati prima di istanziare `RGBMatrix`
- **gpio_slowdown = 2**: punto di partenza per Pi 3; aumentare a 3–4 in caso di sfarfallio
- **Architettura a thread**: rendering nel thread principale, Flask e provider (meteo, borsa, CVE) in thread daemon, comunicazione solo tramite Lock
