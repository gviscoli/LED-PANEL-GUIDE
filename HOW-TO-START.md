# HOW-TO-START — Com'è nato il progetto LED Panel

Questa guida racconta il percorso dall'idea iniziale al primo testo scorrevole sui pannelli: l'esplorazione della
libreria, la scelta e l'acquisto dell'hardware, il cablaggio, i primi esperimenti sul Raspberry Pi.

Per l'architettura software finale vedi [ARCHITETTURA.md](ARCHITETTURA.md), per installazione ed esecuzione il [README.md](README.md).


## Indice

1. [L'idea](#1-lidea)
2. [Esplorazione della libreria rpi-rgb-led-matrix](#2-esplorazione-della-libreria-rpi-rgb-led-matrix)
3. [Scelta e acquisto dei componenti](#3-scelta-e-acquisto-dei-componenti)
4. [Preparazione del Raspberry Pi](#4-preparazione-del-raspberry-pi)
5. [Cablaggio e alimentazione](#5-cablaggio-e-alimentazione)
6. [Primo accensione: gli esperimenti con la libreria](#6-primo-accensione-gli-esperimenti-con-la-libreria)
7. [Problemi incontrati e soluzioni](#7-problemi-incontrati-e-soluzioni)
8. [Dal test al progetto Python](#8-dal-test-al-progetto-python)
9. [Setup finale](#9-setup-finale)
10. [Prossimi passi](#10-prossimi-passi)

---

## 1. L'idea

L'idea è nata come semplice sperimentazione con il Raspberry Pi: volevo costruire un sistema capace di
interagire con dei sensori di diverso tipo per recuperare dall'ambiente circostante delle informazioni per poi eseguire delle azioni.

Il primo progetto è stato proprio questo: collegare il Raspberry a un sensore di umidità, recuperarne i dati e visualizzarli su uno schermo.

Proseguendo con gli esperimenti mi sono imbattuto in un lavoro di **Henner Zeller**, *Controlling RGB LED display
with Raspberry Pi GPIO* e in particolare con lo sviluppo della libreria [rpi-rgb-led-matrix](https://github.com/hzeller/rpi-rgb-led-matrix).

Vedere dei pannelli LED RGB pilotati direttamente dai pin GPIO è stata l'ispirazione per passare dai dati su uno
schermo a qualcosa di più visivo e "vivo".

Quindi mi sono cimentato nel capire in prima battuta che tipo di Hardware era necessario ed ho esplorato i limiti dei pannelli LED. Ho deciso quindi di acquistare il mio primo pannello LED da Amazon. Avevo letto su diversi siti che i pannelli spesso arrivavano con difetti o in alcuni casi non funzionanti. Nel mio caso sono stato fortunato, la mia prima scelta è stata anche quella corretta perchè i pannelli erano perfettamente funzionanti. In realtà, dall'acquisto al vero test su strada sono passati diversi mesi...

I primi test sono stati implmentati utilizzando direttamente la libreria C++ con le demo ufficiali, per poi passare ai binding Python e realizzare il progetto finale.

Dopo aver realizzato i primi esperimenti che mi hanno portato a selezionare le librerie adatte al mio progetto, ho incominciato a realizzare una serie di demo (elencate nella tabella successive), utilizzando diverse tecniche di programmazione led.

Ulteriore step è stato quello di visualizzare sui LED informazioni provenienti da servizi tramite API pubbliche (es. Open.Meteo, Yahoo Finance e uno dei provider dedicatio per NVD NIST) e CISA KEV (vulnerabilità attivamente sfruttate).

Infine ho esteso la soluzione introducendo le capacità di iterazione con il sistema attraverso comandi in linguaggio naturale che sfruttano un Agente dedicato che interpreta la richiesta dell'utente e attraverso di un modello LLM (Cloud o Locale) attiva la scena desiderata.

### Le demo: cosa si può mostrare sui pannelli

Col tempo il progetto è cresciuto in una collezione di *scene*. Tutte condividono la stessa interfaccia (la classe
astratta `Scene`) e lo stesso loop di rendering a 30 FPS, ma si differenziano per **origine del contenuto**,
**parametri** e **dipendenze esterne**. L'elenco completo è in [ARCHITETTURA.md](ARCHITETTURA.md#scene-disponibili).

| Tipologia | Scene | Come si differenzia tecnicamente |
|---|---|---|
| **Testo scorrevole** | `text` | Contenuto fornito a runtime (`text`, `color`, `speed`, `loop`); supporta emoji inline con shortcode `:nome:`. |
| **Animazioni "retro-game"** | `pacman`, `pacman2`, `donkeykong` | Sprite e movimento generati a codice, un solo parametro (`speed`). Nessuna dipendenza di rete. |
| **Cinema / spazio / sport** | `interstellar`, `luna`, `f1` | Animazioni dedicate; `f1` accetta `track_name` per scegliere il tracciato. |
| **A tema (festività)** | `christmas`, `halloween`, `easter`, `epifania` | Grafica stagionale con testo personalizzabile (`custom_text`). |
| **Brand promo** | `accenture`, `aws`, `microsoft`, `google`, `anthropic`, `nvidia`, `ibm`, `redhat` | Logo da `assets/images/<brand>/` + banner da `assets/RollingText/<brand>/`; un file per brand, stessa struttura. |
| **Generica Immagine + Testo** | `imagetext` | Come le brand promo ma parametrica (`image`, `text_file`, `color`, `speed`): non serve scrivere nuovo codice. |
| **Slideshow** | `slideshow` | Legge le immagini di una cartella (`folder`) e le alterna con effetti di transizione. |
| **Dati live** | `weather`, `stocks` | Un *provider* in thread daemon interroga API pubbliche (Open-Meteo, Yahoo Finance, senza API key); la scena legge l'ultimo dato in cache. |
| **Cybersecurity** | `nvd`, `cisa_kev` | Provider dedicato per NVD NIST (ultime 24h, colori per gravità CVSS) e CISA KEV (vulnerabilità attivamente sfruttate). |
| **Controllo** | `blank` | Schermo spento. |

In sintesi, le differenze tecniche si riducono a tre assi:

1. **Contenuto statico vs dinamico**: le demo grafiche e i brand usano asset locali; meteo, borsa e CVE dipendono
   da dati remoti aggiornati in background, così il rendering non si blocca mai su una richiesta di rete.
2. **Codice dedicato vs parametrico**: Pac-Man, Donkey Kong o F1 hanno una classe con la propria logica di
   animazione; `imagetext` e `text` coprono invece molti casi cambiando solo i parametri.
3. **Audio**: a ogni scena può essere associata una traccia (cartella `assets/audio/<demo>/`), riprodotta in loop
   via PulseAudio, oppure scelta con il parametro `audio_track`.

Le scene possono essere lanciate dalla web app, messe in playlist, o richieste in linguaggio naturale all'agente LLM.

![Raccolta delle demo disponibili](docs/images/01-demo-collage.jpg)

---

## 2. Esplorazione della libreria rpi-rgb-led-matrix

Punto di partenza: [hzeller/rpi-rgb-led-matrix](https://github.com/hzeller/rpi-rgb-led-matrix), la libreria C++
(con binding Python) che pilota pannelli LED RGB HUB75 direttamente dai pin GPIO del Raspberry Pi.

Cose da annotare dall'esplorazione:

- **Cosa fa la libreria**: multiplexing dei pannelli HUB75, PWM software, double buffering.
- **Pannelli supportati**: dimensioni (32×16, 32×32, 64×32, 64×64), chain (pannelli in serie) e parallel.
- **Modelli di Raspberry Pi** compatibili e relative prestazioni (differenze Pi 3 / Pi 4 / Pi Zero).
- **Hardware mapping**: `regular`, `adafruit-hat`, `adafruit-hat-pwm`, ecc. — dipende da come si collega il pannello.
- **Opzioni da riga di comando** che si sono rivelate fondamentali (`--led-rows`, `--led-cols`, `--led-chain`,
  `--led-gpio-mapping`, `--led-slowdown-gpio`, `--led-panel-type`).
- **Demo incluse** (`demo`, `text-example`, `scrolling-text-example`, `image-example`) usate per i primi test.
- **Documentazione letta**: README principale, `wiring.md`, sezione troubleshooting, pagina dei binding Python.

![Repository GitHub della libreria](docs/images/02-github-libreria.png)

![Esempio di demo ufficiale della libreria](docs/images/02-demo-ufficiali.jpg)

---

## 3. Scelta e acquisto dei componenti

### 3.1 Elenco componenti
Nella seguente tabellavengono elencati i componenti della mia installazione:

| Componente | Modello / specifiche | Quantità | Dove acquistato | Prezzo |
|---|---|---|---|---|
| Single-board computer | Raspberry Pi 3 | 1 | https://www.amazon.it/Raspberry-PI-3B-1GB-Pi%C3%B9/dp/B0BNJPL4MW/ | 60€ |
| Pannelli LED RGB | 64×32, HUB75, driver FM6126A | 2 | https://www.amazon.it/Waveshare-Full-Color-Matrix-Adjustable-Brightness/dp/B0CLV5MHPX | 35€ |
| Alimentatore | 5V, 5A | 1 | TBD | TBD |
| Microsd |32 GB, classe 10 | 1 | https://www.amazon.it/dp/B06XYDY93V | TBD |
| Cavi / connettori | QUARKZMAN 2Pz Cavo a nastro piatto flessibile passo 2mm L30cm W16mm 16pin | 2 | https://www.amazon.it/dp/B0CQRKZ135 | 12€ |
| Bonnet / HAT (opzionale) | Adafruit Triple LED Matrix Bonnet per Raspberry Pi  |1 | https://www.amazon.it/dp/B0FHJRTJTH?ref_=ppx_hzsearch_conn_dt_b_fed_asin_title_1 | 23€ |
| Casse Bluetooth (audio) | Panasonic SC-HTB200EGK | 1 | https://www.amazon.it/Panasonic-SC-HTB200EGK-Soundbox-Bluetooth-Nero/dp/B07CJ371FZ/ | circa 85€ |

![Panoramica di tutti i componenti acquistati](docs/images/03-componenti-panoramica.jpg)

### 3.2 Raspberry Pi 3

Perché un Pi 3: disponibilità, costo, compatibilità con la libreria. Limiti noti (CPU, necessità di
`gpio_slowdown`).

![Raspberry Pi 3](docs/images/03-raspberry-pi-3.jpg)

### 3.3 Pannelli LED 64×32

Cosa guardare prima dell'acquisto: **pitch** (distanza tra i LED, es. P3 / P4 / P5), **scan rate**, **driver chip**
(il nostro è FM6126A: richiede il flag `--led-panel-type=FM6126A`), connettore HUB75 e qualità delle foto/recensioni.

![Pannello LED 64x32](docs/images/03-Waveshare RGB Full-Color LED Matrix Panel.jpg)


### 3.4 Alimentazione

Calcolo del consumo: ogni pannello 64×32 può assorbire fino a ~4 A a 5V a piena luminosità bianca. Scelta
dell'alimentatore e dei cavi di sezione adeguata.

![Alimentatore 5V](docs/images/03-alimentatore.jpg)

### 3.5 Accessori

Cavi flat HUB75, cavetti power con capicorda, eventuale scheda di adattamento/bonnet, case o supporto.

![Cavi e accessori_1](docs/images/03-Adafruit.jpg)

![Cavi e accessori_2](docs/images/03-cavi.jpg)

### 3.6 Soundbar

Opzionale l'acuisto di una Soundbar per gli effetti sonori

![Soundbar](docs/images/03-Soundbar.JPEG)


---

## 4. Preparazione del Raspberry Pi

- Download e flash del sistema operativo (Raspberry Pi OS) con Raspberry Pi Imager.
- Configurazione iniziale: hostname (`led01`), utente, SSH, Wi-Fi.
- Aggiornamento pacchetti e installazione dipendenze:

```bash
sudo apt-get update
sudo apt-get install -y git cmake build-essential python3-dev python3-pip
```

- **Disabilitazione dell'audio on-board** (`dtparam=audio=off` in `/boot/firmware/config.txt`): entra in conflitto
  con la libreria perché usa lo stesso hardware di temporizzazione.
- Eventuale `isolcpus=3` in `cmdline.txt` per ridurre lo sfarfallio.

![Raspberry Pi Imager](docs/images/04-imager.png)

![Primo accesso via SSH](docs/images/04-ssh.png)

---

## 5. Cablaggio e alimentazione

### 5.1 Collegamento Pi ↔ pannello

Schema dei pin GPIO utilizzati con `hardware_mapping = regular` (riferimento: `wiring.md` della libreria).

![Schema di cablaggio GPIO → HUB75](docs/images/05-schema-cablaggio.png)

![Collegamento reale dei cavi al Raspberry](docs/images/05-collegamento-pi.jpg)

### 5.2 Chain di due pannelli

Il secondo pannello si collega all'uscita (`OUTPUT`) del primo con un flat HUB75: risultato 128×32 logici
(`--led-cols=64 --led-rows=32 --led-chain=2`).

![Chain dei due pannelli](docs/images/05-chain-pannelli.jpg)

### 5.3 Alimentazione dei pannelli

Ogni pannello va alimentato direttamente dall'alimentatore, **non** attraverso il Raspberry. Attenzione a polarità
(rosso +5V / nero GND).

![Cablaggio alimentazione](docs/images/05-alimentazione.jpg)

> ⚠️ Controllare sempre polarità e tensione **prima** di collegare l'alimentatore alla rete.

---

## 6. Primo accensione: gli esperimenti con la libreria

### 6.1 Compilazione della libreria

```bash
git clone https://github.com/hzeller/rpi-rgb-led-matrix.git
cd rpi-rgb-led-matrix
make -C examples-api-use
```

### 6.2 Prima demo

```bash
sudo ./examples-api-use/demo -D0 --led-rows=32 --led-cols=64 --led-chain=2 --led-panel-type=FM6126A
```

Esperimenti da documentare: demo `-D0` … `-D11`, variazione di `--led-brightness`, `--led-slowdown-gpio`,
`--led-pwm-bits`, cambio di hardware mapping.

![Primo "hello world" sui pannelli](docs/images/06-prima-accensione.jpg)

![Demo ufficiale in esecuzione](docs/images/06-demo-in-esecuzione.jpg)

### 6.3 Testo e immagini

Prove con `text-example` (font BDF), `scrolling-text-example` e `led-image-viewer`.

![Test testo scorrevole](docs/images/06-testo.jpg)

### 6.4 Binding Python

```bash
cd rpi-rgb-led-matrix/bindings/python
pip install --break-system-packages scikit-build-core
pip install --break-system-packages .
python3 -c "from rgbmatrix import RGBMatrix; print('OK')"
```

---

## 7. Problemi incontrati e soluzioni

| Sintomo | Causa | Soluzione |
|---|---|---|
| Immagine rumorosa / colori errati | Pannello con driver FM6126A | `--led-panel-type=FM6126A` |
| Sfarfallio | Pi troppo veloce rispetto al pannello | Aumentare `--led-slowdown-gpio` (2 → 3/4) |
| Pannelli che non si accendono | Alimentazione insufficiente / polarità | Verificare alimentatore e cavi |
| Righe o metà immagine sbagliate | Hardware mapping / multiplexing errati | Provare `--led-multiplexing` |
| _da completare_ | _…_ | _…_ |

![Esempio di sfarfallio / problema riscontrato](docs/images/07-problema.jpg)

---

## 8. Dal test al progetto Python

Dopo le demo C++ si è passati ai binding Python:

1. Primo script minimo (`test_led_testo.py`): testo scorrevole sul pannello.
2. Wrapper `RGBMatrix` e double buffering (`SwapOnVsync`).
3. Rendering con Pillow e architettura a `Scene`.
4. Web app Flask per controllare i contenuti dal browser.
5. Layer Agent LLM per comandare le demo con linguaggio naturale.

Dettagli in [ARCHITETTURA.md](ARCHITETTURA.md).

![Prima versione del progetto Python](docs/images/08-primo-script-python.jpg)

![Web UI di controllo](docs/images/08-web-ui.png)

---

## 9. Setup finale

![Setup finale completo](docs/images/09-setup-finale.jpg)

![Demo in esecuzione (meteo, ticker, Pac-Man, …)](docs/images/09-demo-finali.jpg)

---

## 10. Prossimi passi

- [ ] _Idea 1_
- [ ] _Idea 2_
- [ ] Case / cornice definitiva per i pannelli
- [ ] _…_

---

## Risorse utili

- Libreria: <https://github.com/hzeller/rpi-rgb-led-matrix>
- Wiring: <https://github.com/hzeller/rpi-rgb-led-matrix/blob/master/wiring.md>
- Binding Python: <https://github.com/hzeller/rpi-rgb-led-matrix/tree/master/bindings/python>
