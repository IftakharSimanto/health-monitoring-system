# Component list

Parts used in each device, as built.

## Smart pillow

| Part | Qty | Used for |
|---|---|---|
| ESP32 DevKit (ESP32-WROOM-32) | 1 | Controller and Wi-Fi hub |
| AD8232 ECG module with electrode cable | 1 | ECG |
| Disposable ECG electrode pads | 3 | ECG |
| Force sensitive resistor, square, 1.5 inch | 8 | Head pressure and position |
| ADS1115 16-bit ADC module | 1 | Reads 4 of the 8 pressure sensors |
| MPU6050 module (GY-521) | 1 | Tilt and movement |
| INMP441 I2S microphone module | 1 | Sound level |
| DS18B20 waterproof temperature probe | 2 | Body-side and reference temperature |
| INA219 current sensor module | 1 | Battery voltage and current |
| 10 kΩ NTC thermistor | 1 | Battery temperature |
| 18650 Li-ion cell | 2 | Battery, in parallel |
| TP4056 charger module with protection | 1 | Charging |
| MT3608 step-up module | 1 | 5.0 V supply |
| Slide switch | 1 | Power on/off |
| Resistor, 10 kΩ | 9 | 8 for the pressure sensors, 1 for the NTC |
| Resistor, 4.7 kΩ | 1 | DS18B20 pull-up |

## Wristband

| Part | Qty | Used for |
|---|---|---|
| Seeed Studio XIAO ESP32-C6 | 1 | Controller |
| MAX30102 module | 1 | Heart rate |
| MPU6050 module (GY-521) | 1 | Motion and steps |
| BMP280 module, 3.3 V | 1 | Temperature, air pressure, altitude |
| ADS1115 16-bit ADC module | 1 | Skin conductance |
| Finger electrodes | 2 | Skin conductance |
| 3.7 V LiPo battery, 500 mAh | 1 | Power |
| TP4056 charger module with protection | 1 | Charging |
| Resistor, 1 MΩ | 1 | Skin conductance divider |
| Resistor, 100 kΩ | 2 | Battery voltage divider |

## EMG unit

| Part | Qty | Used for |
|---|---|---|
| Seeed Studio XIAO ESP32-C6 | 1 | Controller |
| MyoWare 2.0 muscle sensor | 1 | EMG |
| Disposable electrode pads | 3 | EMG |
| 3.7 V LiPo battery, 500 mAh | 1 | Power |
| TP4056 charger module with protection | 1 | Charging |
| Resistor, 100 kΩ | 2 | Battery voltage divider |

## Shared

Perfboard, pin headers, hook-up wire, JST battery connectors, heat-shrink tubing and solder.

## Extra parts for the PCB versions

The hand-soldered prototypes do not use these. They are only needed to build the [PCB designs](README.md#pcb-designs).

| Part | Pillow | Wristband | EMG unit |
|---|---|---|---|
| JST XH connector, 2 pins, vertical | 12 | 1 | 0 |
| JST XH connector, 3 pins, vertical | 2 | 0 | 0 |
| JST XH connector, 4 pins, vertical | 0 | 1 | 1 |
| JST XH connector, 6 pins, vertical | 1 | 0 | 0 |
| JST PH connector, 2 pins, vertical | 0 | 1 | 1 |
| Mounting screws | 4 x M3 | 4 x M2 | 4 x M2 |
