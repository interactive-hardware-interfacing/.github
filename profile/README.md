# Interactive Hardware Interfacing

**Instruments that run in the browser and talk to real hardware.**

This organization collects educational demos and labs for working with hardware. Each project is designed to be used from a single web page. Most connect to a microcontroller over USB using the browser's built-in [Web Serial](https://developer.mozilla.org/en-US/docs/Web/API/Web_Serial_API) API, so there is nothing to install and no server to run: open the page, plug in the board, click **Connect**. Every hardware tool also has a **Try without hardware** mode, and some projects are pure simulations that never need a board.

🌐 **Live site:** https://interactive-hardware-interfacing.github.io/ — the landing page for all demos and projects.

---

## Sample Projects

### Wireless communication demos

A series of hands-on demos built around pairs (or small swarms) of **Seeed XIAO ESP32-C3** boards talking over **ESP-NOW**. Each one isolates a single idea about how wireless data actually moves.

| Demo | What it teaches | Hardware | Live |
|---|---|---|---|
| [**morse-key-demo**](https://github.com/interactive-hardware-interfacing/morse-key-demo) | Signaling and encoding. Tap a key, hear a beep, watch the input decode into letters in real time. Wired mode (one board + push button; the page makes the sound) or wireless mode (key board → bridge board, with timestamps and sequence numbers so the rhythm survives the radio). A keyboard mode uses the spacebar and needs no hardware at all. | 1–2 × XIAO ESP32-C3 | [▶ Open](https://interactive-hardware-interfacing.github.io/morse-key-demo/) |
| [**packet-inspector-demo**](https://github.com/interactive-hardware-interfacing/packet-inspector-demo) | What's inside a packet. A "Wireshark lite": a packet list you can pause and click through, a color-coded hex dump of each 32-byte ESP-NOW packet with its text, decoded fields, the CRC checked on the page (a button on the sender damages packets on purpose), and live counters for packets/sec, sequence-gap losses, and RSSI. | 2 × XIAO ESP32-C3 (bridge + TX) | [▶ Open](https://interactive-hardware-interfacing.github.io/packet-inspector-demo/) |
| [**wireless-address-demo**](https://github.com/interactive-hardware-interfacing/wireless-address-demo) | Addressing: unicast vs. broadcast. Send a message to one node or to all; only the addressed node's LED responds. Switch to MAC unicast and the other nodes never hear it, and the radio returns an ACK; broadcasts get none. | 4 × XIAO ESP32-C3 (bridge + 3 nodes) | [▶ Open](https://interactive-hardware-interfacing.github.io/wireless-address-demo/) |
| [**bus-protocol-demo**](https://github.com/interactive-hardware-interfacing/bus-protocol-demo) | Wired buses, bit by bit: how a sensor talks to the chip before anything goes over the air. One board bit-bangs UART, I²C and SPI in slow motion on real pins and reads back what the wires carry; the page draws every bit as a timing diagram and decodes it like a logic analyser (start and stop bits, addresses, ACK/NACK, repeated STARTs, chip selects). Break the receiver on purpose: a UART at the wrong baud rate, an SPI decoder in the wrong mode, missing I²C pull-ups. *In testing.* | 1 × XIAO ESP32-C3 + jumpers (optional I²C sensor, SPI flash) | [▶ Open](https://interactive-hardware-interfacing.github.io/bus-protocol-demo/) |
| [**telemetry-demo**](https://github.com/interactive-hardware-interfacing/telemetry-demo) | Sensor data over the air. An HC-SR04 ultrasonic sensor measures distance on one board and streams it to another; the page shows the live reading beside the raw bytes, with the distance field highlighted and the little-endian decoding written out. Swap in your own sensor by editing one function and three labels. | 2 × XIAO ESP32-C3 + HC-SR04 | [▶ Open](https://interactive-hardware-interfacing.github.io/telemetry-demo/) |
| [**rssi-demo**](https://github.com/interactive-hardware-interfacing/rssi-demo) | Range and signal degradation. Walk one board away from the other and watch RSSI fall and packets drop. Step the TX power (2–20 dBm) with a button; mark taped floor distances to build a signal-vs-distance chart and fit a path-loss exponent. | 2 × XIAO ESP32-C3 (bridge + battery-powered TX) | [▶ Open](https://interactive-hardware-interfacing.github.io/rssi-demo/) |
| [**espsdr-demo**](https://github.com/interactive-hardware-interfacing/espsdr-demo) | The spectrum itself. Turns a XIAO ESP32-C3 into a simple 2.4 GHz software-defined radio with live spectrum, waterfall, and raw I/Q views. An optional second board acts as a beacon to give you something to look at. Uses stock [ESPARGOS](https://espargos.net/) ESP-SDR receiver firmware. | 1–2 × XIAO ESP32-C3 | [▶ Open](https://interactive-hardware-interfacing.github.io/espsdr-demo/) |

### Electronics lab instruments

| Lab | What it does | Hardware | Live |
|---|---|---|---|
| [**led-iv-lab**](https://github.com/interactive-hardware-interfacing/led-iv-lab) | A browser-based curve tracer for an undergraduate electronics lab. Pick one of four LEDs (red, amber, green, blue), sweep the drive voltage, and plot forward voltage vs. current live. Firmware in Arduino C++ with a CircuitPython alternative. | Adafruit ItsyBitsy M4 + lab LED board | [▶ Open](https://interactive-hardware-interfacing.github.io/led-iv-lab/) |

### Simulations

| Lab | What it does | Hardware | Live |
|---|---|---|---|
| [**intro-emf-lab**](https://github.com/interactive-hardware-interfacing/intro-emf-lab) | Fourteen interactive field simulators for an introductory electromagnetism course: Coulomb superposition, Gauss's law, boundary conditions and dielectrics, capacitance, conduction, transmission lines, Biot–Savart, inductors, and 2-D FDTD. Plain ES modules, heavy solvers in a web worker, every result reproducible from the page URL. | None | [▶ Open](https://interactive-hardware-interfacing.github.io/intro-emf-lab/) |
| [**signal-modulation-lab**](https://github.com/interactive-hardware-interfacing/signal-modulation-lab) | Signals and modulation for a communications course, in eleven tabs: AM, FM and PM; demodulation in noise; a superheterodyne AM receiver at real broadcast-band frequencies (image frequency, IF filter, LO above or below); a typed message through constellations from BPSK to 256-QAM with exact bit-error-rate curves; GFSK (nRF24L01, Bluetooth LE, GMSK); OFDM with a cyclic prefix and channel equalization; DSSS and LoRa spread spectrum; sampling, time and frequency, and the FFT. Plain ES modules, every view reproducible from the page URL, numbers checked against an independent NumPy reference. *In testing.* | None | [▶ Open](https://interactive-hardware-interfacing.github.io/signal-modulation-lab/) |
| [**analog-circuits-lab**](https://github.com/interactive-hardware-interfacing/analog-circuits-lab) | Analog circuits for a first electronics course, in seven tabs: AC to DC with half-wave, centre-tapped and bridge rectifiers, then Zener, linear and buck-converter regulators; RC and RLC filters with Bode plots, poles and step responses; op-amp amplifiers, integrators and differentiators with a real op-amp (gain–bandwidth, slew rate, rails); comparators and the Schmitt trigger; and Hartley, Colpitts, Wien-bridge and RC phase-shift oscillators starting up from a tiny kick. Every tab draws its circuit; plain ES modules, every view reproducible from the page URL. *In testing.* | None | [▶ Open](https://interactive-hardware-interfacing.github.io/analog-circuits-lab/) |

### Site

| Repo | Purpose |
|---|---|
| [**interactive-hardware-interfacing.github.io**](https://github.com/interactive-hardware-interfacing/interactive-hardware-interfacing.github.io) | The landing page that links to all of the tools above. |

---

## How these work

- **One page per instrument.** Each tool is a self-contained HTML/JS page in its own repository, served by GitHub Pages. No build step, no framework, no backend.
- **Plain-text protocols.** Boards speak simple line-based text (commands like `SET 2.4` or `MEAS`, and one JSON object per line from the wireless bridges), so every instrument also works from a serial terminal or a Python script. Each repo documents its protocol in `PROTOCOL.md`.
- **Browser APIs, not drivers.** Web Serial (and WebUSB where needed) replace per-OS driver installs. Chrome or Edge on a desktop/laptop is required for hardware mode; the simulator mode runs in any browser.
- **Firmware included.** Every hardware repo ships the microcontroller code (mostly CircuitPython) plus wiring diagrams in `wiring/`.
- **Works offline.** Fonts and every other asset are in the repo; pages make no third-party requests.
- **Checked on every push.** Each repo's `tests/` runs in GitHub Actions: the page in headless Chrome with its simulator, and, for the wireless demos, the firmware on a simulated radio.

## Running locally

Web Serial requires a secure context and ES modules won't load from `file://`, so pages must be served from `https://` or `localhost`. From any repo:

```bash
python -m http.server 8000
# then open http://localhost:8000
```

## Contributing

Issue reports are welcome on the individual repositories. Pull requests will be reviewed but are not actively solicited, since this material was developed to accompany specific course labs and demos. Forking a project for your own course or demo is highly encouraged.

## License

Most projects are released under **GPL-2.0**.

`espsdr-demo` is **GPL-3.0-or-later** because it borrows structure from ESPARGOS's `esp-web-sdr`; the ESP-SDR receiver firmware remains under ESPARGOS's own license.

See each repository's `LICENSE` file for details.

## Maintainer

Built and maintained by [LC Linkous](https://lc-linkous.github.io/).
