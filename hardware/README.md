# Hardware designs

Schematics, PCB designs and wiring for the three devices. Made with KiCad 10. Open the `.kicad_pro` file in each folder.

> **The PCBs are designs only and have not been manufactured.** The working prototypes are hand-soldered on perfboard, using the same wiring as these schematics.

| Device | Schematic | PCB design | KiCad files |
|---|---|---|---|
| Smart pillow | [PDF](pillow/pillow_schematic.pdf) | [PDF](pillow/pillow_pcb.pdf) | [folder](pillow) |
| Wristband | [PDF](wristband/wristband_schematic.pdf) | [PDF](wristband/wristband_pcb.pdf) | [folder](wristband) |
| EMG unit | [PDF](emg_unit/emg_unit_schematic.pdf) | [PDF](emg_unit/emg_unit_pcb.pdf) | [folder](emg_unit) |

See also the [component list](COMPONENTS.md).

## Before you build a PCB from these files

- The boards are single-sided, with copper on the bottom. Red lines on top are jumper wires.
- Each module is drawn as a labelled pin header. The pin order follows the schematic, **not** the pin order of the real breakout board. Wire each module by pin name, or change the footprint to match your module.
- The boards pass KiCad's design rule check for clearance and unconnected nets, but nobody has built one yet.

## Wiring: smart pillow (ESP32 DevKit, WROOM-32)

| Part | Pin | Connects to |
|---|---|---|
| MPU6050 (0x68), INA219 (0x40), ADS1115 (0x48) | SDA / SCL | D21 / D22 |
| MPU6050 AD0, ADS1115 ADDR | | GND |
| AD8232 ECG | OUTPUT | VP (GPIO36) |
| | LO+ / LO- | RX2 (GPIO16) / TX2 (GPIO17) |
| | SDN | D23 |
| | RA / LA / RL | ECG- / ECG+ / reference electrode |
| INMP441 microphone | SCK / WS / SD | D27 / D26 / D19 |
| | L/R | GND |
| 2 x DS18B20 | DATA | D25, with one 4.7 kΩ resistor to 3V3 |
| Pressure sensors P1 to P4 | | ADS1115 A0 to A3 |
| Pressure sensors P5 to P8 | | D32, D33, D34, D35 |
| Battery NTC | | VN (GPIO39) |

- Each pressure sensor goes from 3V3 to its input, with a 10 kΩ resistor from the input to GND.
- The NTC goes from VN to GND, with a 10 kΩ resistor from VN to 3V3.
- **Power:** two 18650 cells in parallel → INA219 (VIN+ to VIN-) → TP4056 B+ → TP4056 OUT+ → switch → MT3608 set to 5.0 V → VIN pin. Set the MT3608 to 5.0 V before connecting the ESP32.
- Only TP4056 B- connects to the minus side of the cells. All other grounds go to TP4056 OUT-.

## Wiring: wristband (Seeed XIAO ESP32-C6)

| Part | Pin | Connects to |
|---|---|---|
| MPU6050 (0x68), BMP280 (0x76), MAX30102 (0x57), ADS1115 (0x48) | SDA / SCL | D4 / D5 |
| MPU6050 AD0, BMP280 SDO, ADS1115 ADDR | | GND |
| BMP280 | CSB | 3V3 |
| Skin electrode 1 | | 3V3 |
| Skin electrode 2 | | ADS1115 A0, with a 1 MΩ resistor to GND |
| Battery divider, 100 kΩ + 100 kΩ | middle | D0 |

- **Power:** 3.7 V LiPo → TP4056 B+ / B-. TP4056 OUT+ → XIAO BAT+ pad, OUT- → GND.

## Wiring: EMG unit (Seeed XIAO ESP32-C6)

| Part | Pin | Connects to |
|---|---|---|
| MyoWare 2.0 | VIN / GND | 3V3 / GND (not 5 V, so its outputs stay below 3.3 V) |
| | ENV | D1 |
| | RAW | D2 |
| Battery divider, 100 kΩ + 100 kΩ | middle | D0 |

- **Power:** 3.7 V LiPo → TP4056 B+ / B-. TP4056 OUT+ → XIAO BAT+ pad, OUT- → GND.
- **Electrodes:** MID and END on the muscle along the fibres, REF on bone or a non-muscle area.

## Safety

When ECG or EMG electrodes are on a person, run the device from its battery only. Never connect a charger, or a laptop that is plugged into the wall, while the electrodes are attached.

## License

Copyright © 2026 Md. Iftakhar Hossain Simanto and MdShahariareMahamud. These designs are licensed under [CERN-OHL-P-2.0](../LICENSE), without any warranty.
