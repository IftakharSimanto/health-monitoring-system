# Multi-Sensor Health Monitoring System

Three ESP32 devices that read body signals and show them live on a phone or laptop: a **smart pillow**, a **wristband** and an **EMG muscle unit**. The pillow acts as the hub. It finds the other two over Wi-Fi and serves all three from one dashboard and one JSON API. No cloud or internet connection is needed.

This repository contains the **open hardware designs** (schematics, PCB designs, wiring and component list) and a description of the software. The source code is not published here at the moment.

> This is a working prototype, not a medical device.

<img src="images/dashboard-hub.png" alt="Pillow hub dashboard showing the pillow, wristband and EMG unit" width="800">

*Pillow hub dashboard showing all three devices live on one page.*

## Features

- **ECG:** live filtered waveform, beat detection and signal quality
- **Heart rate:** optical pulse sensing with its own beat detector
- **EMG:** muscle activity level, relaxed baseline, contraction and repetition detection
- **Pillow:** head pressure map, centre of pressure, position changes, sound level and a simple snore indicator
- **Wristband:** skin conductance, motion, steps, temperature and relative altitude
- **System:** battery monitoring, Wi-Fi setup page, live web dashboard on every device, JSON API and live stream

## Architecture

```mermaid
flowchart LR
  W[Wristband] -- JSON over Wi-Fi --> P[Smart pillow: hub]
  E[EMG unit] -- JSON over Wi-Fi --> P
  P -- web dashboard --> U[Phone or laptop browser]
  P -- JSON API and live stream --> A[Other apps]
```

- Every device has its own hotspot and dashboard, so each one also works alone.
- When the hub is on, the other two join it automatically. The hub discovers them through its list of connected devices and mDNS, then reads each one every second.
- If a device goes offline, the hub marks it as offline and keeps serving the rest.
- Each device can remember up to 5 other Wi-Fi networks, added from a setup page.

## Data flow on each device

```mermaid
flowchart LR
  S[Sensors] --> T[Fixed-rate sampling] --> F[Filtering] --> D[Detection: beats, contractions, movement] --> J[JSON state]
  J --> H[Dashboard]
  J --> R[HTTP API]
  J --> L[Live stream every 250 ms]
```

ECG and EMG are sampled in dedicated FreeRTOS tasks, so Wi-Fi and web traffic do not leave gaps in the signal.

## API

| What | How |
|---|---|
| All three devices in one reply | JSON over HTTP |
| Live updates every 250 ms | Server-Sent Events |
| ECG waveform | 125 samples per second, sent incrementally so a client gets only the new samples |
| One device only | JSON over HTTP |
| Actions | Re-zero the pressure sensors, reset counters, calibrate EMG |

Cross-origin requests are allowed, so a web app can read the data directly.

## Signal processing

| Signal | Approach |
|---|---|
| ECG | 500 Hz sampling, 0.5 Hz high-pass, 50 and 100 Hz notch, 40 Hz low-pass, then QRS detection in the style of Pan-Tompkins with an adaptive threshold |
| Heart rate | DC removal, low-pass filter, adaptive threshold, median of the last 5 beat intervals |
| EMG | 1 kHz sampling. The envelope is averaged over 100 ms, exactly 5 cycles of 50 Hz mains, so mains ripple cancels out. The raw channel gets a 20 Hz high-pass and a 50 Hz notch. A noise-based deadband keeps a relaxed muscle at zero |
| Pressure | Median and smoothing filter, automatic re-zeroing, centre-of-pressure calculation |
| Sound | 16 kHz sampling, approximate dB SPL, share of low-frequency energy as a simple snore indicator |

## Hardware

### Schematics and PCB designs

| Device | Schematic | PCB design | KiCad files |
|---|---|---|---|
| Smart pillow | [PDF](hardware/pillow/pillow_schematic.pdf) | [PDF](hardware/pillow/pillow_pcb.pdf) | [folder](hardware/pillow) |
| Wristband | [PDF](hardware/wristband/wristband_schematic.pdf) | [PDF](hardware/wristband/wristband_pcb.pdf) | [folder](hardware/wristband) |
| EMG unit | [PDF](hardware/emg_unit/emg_unit_schematic.pdf) | [PDF](hardware/emg_unit/emg_unit_pcb.pdf) | [folder](hardware/emg_unit) |

[Wiring tables](hardware/README.md) · [Component list](hardware/COMPONENTS.md)

**The PCBs are designs only and have not been manufactured.** The working prototypes are hand-soldered on perfboard.

#### Smart pillow

**3D view**

![Pillow PCB, 3D view](images/pillow-pcb-3d.png)

![Pillow PCB, top view](images/pillow-pcb-3d-top.png)

**2D layout**

![Pillow PCB, 2D layout with dimensions](images/pillow-pcb-layout.svg)

**Routing** (KiCad layer colours. Red: top copper, blue: bottom copper, with the ground pour, pads and net names)

![Pillow PCB routing](images/pillow-pcb-routing.png)

**Bottom side**

![Pillow PCB, bottom side](images/pillow-pcb-3d-bottom.png)

**Schematic**

![Pillow schematic](images/pillow-schematic.svg)

#### Wristband

**3D view**

![Wristband PCB, 3D view](images/wristband-pcb-3d.png)

![Wristband PCB, top view](images/wristband-pcb-3d-top.png)

**2D layout**

![Wristband PCB, 2D layout with dimensions](images/wristband-pcb-layout.svg)

**Routing** (KiCad layer colours. Red: top copper, blue: bottom copper, with the ground pour, pads and net names)

![Wristband PCB routing](images/wristband-pcb-routing.png)

**Bottom side**

![Wristband PCB, bottom side](images/wristband-pcb-3d-bottom.png)

**Schematic**

![Wristband schematic](images/wristband-schematic.svg)

#### EMG unit

**3D view**

![EMG unit PCB, 3D view](images/emg_unit-pcb-3d.png)

![EMG unit PCB, top view](images/emg_unit-pcb-3d-top.png)

**2D layout**

![EMG unit PCB, 2D layout with dimensions](images/emg_unit-pcb-layout.svg)

**Routing** (KiCad layer colours. Red: top copper, blue: bottom copper, with the ground pour, pads and net names)

![EMG unit PCB routing](images/emg_unit-pcb-routing.png)

**Bottom side**

![EMG unit PCB, bottom side](images/emg_unit-pcb-3d-bottom.png)

**Schematic**

![EMG unit schematic](images/emg_unit-schematic.svg)

## Software challenges

| Problem | Cause | Fix |
|---|---|---|
| Heart rate jumped around | Automatic LED brightness changes cut into the pulse signal | Brightness is adjusted only during the first 6 seconds |
| 50 Hz mains noise on ECG and EMG | Mains pickup | Notch filters, and a 100 ms EMG window that cancels 50 Hz |
| EMG readings stuck at the maximum | Saturated input | The firmware detects saturation, warns the user and refuses to calibrate on a bad signal |
| Analog reads failed at random | Two tasks used the ADC at the same time | One task now owns the ADC |
| Temperature probes returned checksum errors | Bit timing was too slow because the pin mode was switched for every bit | Used an open-drain output, and added a repeated search so probes can be plugged in while running |
| Motion sensor was rejected by its library | A clone chip reported a different ID | Wrote direct register access instead of using the library |
| Sensors dropped off the bus | Intermittent connections | The firmware re-detects a missing sensor and starts it again |
| Hub firmware did not fit in flash | The app is about 1.27 MB | Changed the flash partition layout |

## Built with

ESP32, KiCad, Arduino C++, FreeRTOS, HTML, CSS, JavaScript, REST, Server-Sent Events, mDNS

## Contributors

Built together by [IftakharSimanto](https://github.com/IftakharSimanto) and [MdShahariareMahamud](https://github.com/MdShahariareMahamud).

## License

Copyright © 2026 Md. Iftakhar Hossain Simanto and MdShahariareMahamud.

The hardware designs in the [`hardware`](hardware) folder are licensed under the [CERN Open Hardware Licence Version 2 - Permissive](LICENSE) (CERN-OHL-P-2.0). You may use, change, make and sell them if you keep the copyright and license notices. They come without any warranty. The 3D models of the modules contain parts from the KiCad libraries and are licensed under CC-BY-SA 4.0, as described in the [library folder](hardware/library/README.md).
