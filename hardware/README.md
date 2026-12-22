# Hardware designs

Schematics, PCB designs and wiring for the three devices. Made with KiCad 10. Open the `.kicad_pro` file in each folder.

> **The PCBs are designs only and have not been manufactured.** The working prototypes are hand-soldered on perfboard, using the same wiring as these schematics.

| Device | Schematic | PCB design | KiCad files |
|---|---|---|---|
| Smart pillow | [PDF](pillow/pillow_schematic.pdf) | [PDF](pillow/pillow_pcb.pdf) | [folder](pillow) |
| Wristband | [PDF](wristband/wristband_schematic.pdf) | [PDF](wristband/wristband_pcb.pdf) | [folder](wristband) |
| EMG unit | [PDF](emg_unit/emg_unit_schematic.pdf) | [PDF](emg_unit/emg_unit_pcb.pdf) | [folder](emg_unit) |

See also the [component list](COMPONENTS.md).

## PCB designs

| Board | Size | Layers | Mounting holes |
|---|---|---|---|
| Smart pillow | 104 x 97 mm | 2 | 4 x M3 |
| Wristband | 66 x 47 mm | 2 | 4 x M2 |
| EMG unit | 37 x 47 mm | 2 | 4 x M2 |

- Black solder mask with white text. Ground is poured on both layers and joined with a regular grid of vias. The area under each ESP32 antenna is kept free of copper.
- Track widths are 0.3 mm for signals and 0.6 mm for 3.3 V. Battery and 5 V tracks are 1.2 mm on the pillow and 0.8 mm or more on the two small boards.
- Modules plug into pin headers. Sensors, batteries and the switch connect through JST plugs at the board edges.
- All three boards pass KiCad's design rule check with no errors, no unrouted connections and no differences from the schematic. Nobody has built one yet.
- The symbols, footprints and 3D shapes are in [`library`](library). The 3D models of the modules were made for this project from KiCad's own chip, connector and header models. They follow the common version of each module, so small parts may sit differently on yours.

### Check your modules before ordering a PCB

Breakout boards with the same name are sold in different layouts. Compare the pin order and hole spacing of your modules with the footprints first:

| Module | Layout used here |
|---|---|
| ESP32 DevKit V1 | 30 pins, rows 25.4 mm apart |
| AD8232 | SparkFun layout |
| TP4056 | USB-C version with battery protection |
| MT3608, INA219, ADS1115, GY-521, GY-BMP280 | common blue or purple breakout boards |

### Connector pins

Pin 1 is the square pad.

| Board | Connector | Type | Pins, starting at pin 1 |
|---|---|---|---|
| Pillow | P1 to P8, pressure sensors | JST XH, 2 pins | signal, 3V3 |
| | U6 and U7, DS18B20 | JST XH, 3 pins | DATA, VDD, GND |
| | TH1, battery NTC | JST XH, 2 pins | signal, GND |
| | J1, INMP441 | JST XH, 6 pins | SCK, WS, SD, VDD, GND, L/R |
| | BT1 and BT2, 18650 cells | JST XH, 2 pins | +, - |
| | SW1, power switch | JST XH, 2 pins | to MT3608 VIN+, from TP4056 OUT+ |
| Wristband | J1, MAX30102 | JST XH, 4 pins | VIN, GND, SCL, SDA |
| | J2, skin electrodes | JST XH, 2 pins | electrode 2 (signal), electrode 1 (3V3) |
| | BT1, LiPo | JST PH, 2 pins | +, - |
| EMG unit | J1, MyoWare 2.0 | JST XH, 4 pins | VIN, GND, ENV, RAW |
| | BT1, LiPo | JST PH, 2 pins | +, - |

Battery plugs are not always wired the same way. Check + and - before plugging one in.

## Wiring: smart pillow (ESP32 DevKit, WROOM-32)

| Part | Pin | Connects to |
|---|---|---|
| MPU6050 (0x68), INA219 (0x40), ADS1115 (0x48) | SDA / SCL | D21 / D22 |
| MPU6050 AD0, ADS1115 ADDR | | GND |
| AD8232 ECG | OUTPUT | VP (GPIO36) |
| | LO+ / LO- | RX2 (GPIO16) / TX2 (GPIO17) |
| | SDN | D23 |
| | electrode cable | plugs into the jack on the AD8232 module |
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

- Set the MT3608 to 5.0 V before the ESP32 is connected.
- Turn the pillow's power switch off before connecting the ESP32 to USB.
- On the wristband and EMG unit, use only one USB port at a time: the XIAO or the charger.

When ECG or EMG electrodes are on a person, run the device from its battery only. Never connect a charger, or a laptop that is plugged into the wall, while the electrodes are attached.

## License

Copyright © 2026 Md. Iftakhar Hossain Simanto and MdShahariareMahamud. These designs are licensed under [CERN-OHL-P-2.0](../LICENSE), without any warranty.
