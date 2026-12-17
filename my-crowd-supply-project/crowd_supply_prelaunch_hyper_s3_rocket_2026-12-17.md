**Hyper S3 Rocket** is a small ESP32-S3 board that looks after its own battery. Add the optional motion sensors and microSD storage, and it logs rockets and rides, or can transmit the movement of anything else, such as VR trackers. It accommodates up to 2 A of current, provides a Triple Safety Vault™ (double hardware safety plus active monitoring), includes a real-time clock, and comes with optional ±80 g 10-DoF motion sensing and optional MicroSD storage, all in a 20 x 33.5 mm package.

Plug in USB Type-C or connect a solar panel, add the battery you choose, and the board gives your project a steady 3.3 V. The battery covers the rest when solar can't keep up. The ESP32-S3 runs your code, with Wi-Fi and Bluetooth LE to send results wherever you need them. On the LOGGER, onboard sensors record how the board moves.

## Designed to Protect Your Battery

<img src="getting-started/diagrams/Triple_Safety_Vault/Hyper_S3_Rocket_Triple_Safety_Vault_Emblem.png" alt="Triple Safety Vault emblem" width="120">

Mistakes happen: your code can crash, or a power lead can go in backwards. The charger IC and a load switch lockout guard the cell on charge and discharge, and your firmware can lock it out too. Every power input has reverse-polarity protection. The board disconnects the battery if its voltage goes too low or too high or the temperature sensor reads too hot, and it limits the current if the output is shorted or overloaded. Note: always use a hard case to help protect your battery from punctures.

## Compact & Precise

The board fits in a rocket nose cone or a wearable, and its castellated edges let you solder it onto your own design. Six circuit-board layers are designed to keep electrical switching noise contained, and a real-time clock keeps sensor readings aligned. A MAX17260 fuel gauge reports battery voltage, current, and state of charge over I²C. On the LOGGER, the motion sensors can wake the board from deep sleep.

~~~
image:
  name: logger-enclosure-top-and-side
  description: The LOGGER with a small battery (left) and an example 3D-printed enclosure (right), from the top and side. The battery and pin headers are not included. The enclosure is a free download to print yourself
  caption: The LOGGER with a small battery (left) and an example 3D-printed enclosure (right), from the top and side. The battery and pin headers are not included. The enclosure is a free download to print yourself
~~~

## Applications

HYPER S3 ROCKET began with a school problem: student teams launch water rockets and argue about how high theirs went. Put a LOGGER in the nose cone and the argument ends, because the flight is recorded and can be replayed in 3D on a phone.

The same board goes much further. With a protected battery, solar charging and optional motion sensing, it suits wearables, farm sensors, industrial monitoring and interactive devices, anywhere a small, tough, battery-powered ESP32-S3 is needed.

## What Can You Build?

- **Flight and ride logging:** water rockets, roller coasters, drones and rovers
- **Off-grid, solar-powered IoT nodes:** bee hives, weather stations, gate sensors, water meters, tank levels and electric fence alarms for precision agriculture
- **Wearables and VR trackers:** wrist watch, body motion capture and fall alerts
- **Industrial monitoring:** shipping crate recorder, pump monitors and machine vibration
- **Interactive devices:** MIDI drum machine, macro keypad and motion controller

## Features & Specifications

##### Power

- USB-C and `VIN` solar input: 5 V nominal, up to 18 V. Up to 1.1 A input, shared between them
- BQ25188 charger, I²C configurable, for single-cell Li-ion, Li-Po or LiFePO4
- 3.3 V buck-boost output: up to 2 A with 3.0 V or more in, 1.5 A with 2.7 V or more in
- Battery supplements a weak input. The JST connectors are rated for 2 A; the MODULE's `B+` pad handles up to 3 A discharge when the charger's battery current limit is set to 3 A over I²C
- Deep sleep: about 80 µA expected minimum current consumption
- Ships in storage mode: activate the battery rail with GPIO 21 in firmware. Examples are provided

##### Protection

- Triple Safety Vault: double hardware safety (charger IC plus load switch lockout) and active monitoring
- Overvoltage and over-temperature lockout on charge and discharge; undervoltage, overcurrent and short-circuit protection
- Reverse-polarity protection on every power input (MOSFETs and Schottky diodes), and ESD protection on USB, `VIN`, `VOUT` and the battery input

##### Precision

- ESP32-S3-MINI-1-N8: dual-core 240 MHz, Wi-Fi, Bluetooth LE (certification held by the radio module), 8 MB flash, no PSRAM
- SiTime SiT1532 RTC oscillator, rated ±100 ppm (measured 6 ppm on one prototype)
- MAX17260 fuel gauge: battery voltage, current and state of charge over I²C, plus battery-connection status using GPIO 16
- Wake on motion (LOGGER): the motion sensors wake the board from deep sleep
- 16 external GPIOs (GPIO 1-14 plus UART Tx/Rx on GPIO 43/44), plus SMD GPIO pads on the back: 5 on the LOGGER and DATA, 18 on the CHARGE and MODULE
- Six-layer PCB with 1 oz copper and two unbroken ground planes
- Program in Arduino, MicroPython or ESP-IDF

##### Portability

- 20 x 33.5 mm and 3-4 g (the MODULE is narrower, 17.8 mm; see the comparison table)
- Castellated edges on every version, to solder onto your own design
- Breadboard through-holes on all but the MODULE (pin headers not supplied)

Note, this is a development board and is not certified to any industry standard.

## Four Versions: CHARGE, DATA, LOGGER, and MODULE

We are offering four versions of Hyper S3 Rocket:

~~~
image:
  name: four-versions
  caption: "Renders of the four versions, front (top row) and back (bottom row). From left: CHARGE, DATA, LOGGER and MODULE"
  description: "Renders of the four versions, front (top row) and back (bottom row). From left: CHARGE, DATA, LOGGER and MODULE"
~~~

|                                        | CHARGE           | DATA                 | LOGGER                             | MODULE           |
| -------------------------------------- | ---------------- | -------------------- | ---------------------------------- | ---------------- |
| **Best for**                           | Your own sensors | Logging your sensors | Motion & flights                   | Your own product |
| **Firmware as shipped**                | MicroPython      | MicroPython          | Flight logging and 3D replay **¹** | MicroPython      |
| **Battery connection**                 | JST              | JST                  | JST                                | `B+` pad         |
| **Onboard chip thermistors**           | Yes              | Yes                  | Yes                                | No **²**         |
| **Breadboard through-holes**           | Yes              | Yes                  | Yes                                | No               |
| **microSD (4-bit SDMMC, up to 32 GB)** | No               | Yes                  | Yes                                | No               |
| **Rear red LED**                       | No               | Yes                  | Yes                                | No               |
| **10-DoF sensors with wake on motion** | No               | No                   | Yes                                | No               |
| **Width (mm / in)**                    | 20 / 0.79        | 20 / 0.79            | 20 / 0.79                          | 17.8 / 0.70      |
| **Length (mm / in)**                   | 33.5 / 1.32      | 33.5 / 1.32          | 33.5 / 1.32                        | 33.5 / 1.32      |
| **Height (mm / in)**                   | 10.5 / 0.41      | 10.5 / 0.41          | 10.5 / 0.41 **³**                  | 5 / 0.20         |
| **Weight (g / oz)**                    | 4 / 0.14         | 4 / 0.14             | 4 / 0.14                           | 3 / 0.11         |

**¹** - _With free online updates for one year_  
**²** - _Fit your own thin-film NTC thermistors (10 kΩ and 100 kΩ, beta 3435) for temperature protection_  
**³** - _With a small 200 mAh battery, LOGGER is 12.5 mm (0.49 in) thick and about 10 g (0.35 oz). Battery, microSD card and pin headers are not included_

## Comparisons

Here is how HYPER S3 ROCKET compares with four popular ESP32-S3 boards on power, battery protection, sensing, storage and timekeeping.

|   | HYPER S3 ROCKET | [Adafruit ESP32-S3 Feather][1] | [Seeed XIAO ESP32-S3][2] | [Unexpected Maker FeatherS3\[D\]][3] | [SparkFun Thing Plus ESP32-S3][4] |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Developer** ~info | STEM FORGE ~info | Adafruit ~info | Seeed Studio ~info | Unexpected Maker ~info | SparkFun ~info |
| **Form factor** ~info | All castellated; LOGGER, DATA and CHARGE also have through-holes ~info | Feather ~info | XIAO ~info | Feather ~info | Thing Plus (Feather footprint) ~info |
| **Size (mm)** | 20 x 33.5 (MODULE 17.8 wide) ~warning | 52.3 x 22.7 x 7.2 ~danger | 21 x 17.8 ~success | 52.3 x 22.9 ~danger | about 65 x 23 ~danger |
| **Weight** | 3-4 g ~success | 6.3 g ~warning | 3 g ~success | 4.2 g ~success | Not listed ~active |
| **Flash / PSRAM** | 8 MB / none ~warning | 4 MB / 2 MB ~danger | 8 MB / 8 MB ~success | 16 MB / 8 MB ~success | 4 MB / 2 MB ~danger |
| **External GPIO** | 16 + 5 SMD (LOGGER, DATA) + 18 SMD (CHARGE, MODULE) ~success | 20 ~success | 11 + 4 SMD ~warning | 21 ~success | 21 ~success |
| **Radio certification** | Radio module certified (FCC, CE, ISED, TELEC, KCC, SRRC) ~success | Radio module certified (FCC, CE, ISED, TELEC, KCC, SRRC) ~success | Radio certified assembled (FCC, TELEC) ~warning | No ~danger | Radio module certified (FCC, CE, ISED, TELEC, KCC, SRRC) ~success |
| **Charging inputs** | USB-C and Solar ~success | USB-C ~warning | USB-C ~warning | USB-C ~warning | USB-C ~warning |
| **Charge current** | Configurable, up to 1 A ~success | Not listed ~active | 50 mA (Plus: 100 mA) ~danger | Not listed ~active | about 214 mA ~warning |
| **3.3 V regulator** | 2000 mA (max) buck-boost ~success | 500 mA peak + 600 mA switchable ~warning | up to 700 mA ~warning | 2 x 700 mA LDO ~warning | 500 mA LDO ~danger |
| **Hardware battery protection** | Two layers on discharge: charger IC (UVLO, over-current limit, OVLO, NTC) + load switch, supervisor, comparators (OVLO, UVLO, NTC) ~success | LiPo charging; no protection listed ~danger | Charge side only (input OVP) ~warning | LiPo charging; no protection listed ~danger | Charge side only (input UVLO) ~warning |
| **Additional safety** | Reverse polarity on all power inputs; ESD on USB D+/D−, VIN, VOUT and battery; 18 V tolerance on VIN; battery input up to 6 V ~success | Not listed ~active | Not listed ~active | Not listed ~active | Not listed ~active |
| **Battery gauge** | MAX17260: voltage, current and state of charge ~success | MAX17048 ~warning | No ~danger | I²C fuel gauge ~warning | MAX17048 ~warning |
| **microSD** | 4-bit SDMMC (DATA, LOGGER) ~success | No ~danger | 1-bit SPI (Sense version only) ~warning | No ~danger | 4-bit SDMMC ~success |
| **Motion sensors** | ±80 g 10-DoF with wake on motion (LOGGER) ~success | No ~danger | No ~danger | No ~danger | No ~danger |
| **Real-time clock** | SiT1532 MEMS RTC ~success | No ~danger | No ~danger | No ~danger | No ~danger |
| **Castellated edges** | Yes, all versions ~success | No ~danger | Yes ~success | No ~danger | No ~danger |

[1]: https://www.adafruit.com/product/5477
[2]: https://wiki.seeedstudio.com/xiao_esp32s3_getting_started/
[3]: https://core-electronics.com.au/catalog/product/view/sku/CE10241
[4]: https://www.sparkfun.com/products/24408

## Open Source

While our board design and LOGGER software are proprietary, our firmware examples are open source.

- **Firmware examples:** Apache-2.0. Browse the [Arduino and MicroPython examples on GitHub](https://github.com/sf-ptal78/HYPER-S3-ROCKET/tree/main/Firmware/Examples).
- **LOGGER software:** closed, delivered by encrypted over-the-air update and licensed to your board. This protects the integrity of the STEMFORGE Rockets & Engineering Challenge competitive events. You can run your own firmware on any board.

You can read our [hardware architecture and specifications](https://github.com/sf-ptal78/HYPER-S3-ROCKET/blob/main/my-crowd-supply-project/HYPER-S3-ROCKET-Hardware-Architecture-Specifications.md) and view the [pinout diagram](https://github.com/sf-ptal78/HYPER-S3-ROCKET/blob/main/my-crowd-supply-project/getting-started/images/Hyper_S3_Rocket_Functional_Pinout_Diagram.png) and [functional block diagram](https://github.com/sf-ptal78/HYPER-S3-ROCKET/blob/main/my-crowd-supply-project/getting-started/images/Hyper-S3-Rocket-Functional-Block-Diagram.png) on GitHub. If you'd like to contribute, feel free to [open an issue](https://github.com/sf-ptal78/HYPER-S3-ROCKET/issues) with questions about the example firmware or [submit a pull request](https://github.com/sf-ptal78/HYPER-S3-ROCKET/pulls) to suggest changes.

## Interested in This Project?

You can sign up at the [top of this page](#) to be notified when the campaign launches and to receive other updates. We only send out relevant content, and you can unsubscribe at any time.

~~~
image:
  name: solar-logger-white
  caption: The LOGGER charging a small battery from a solar panel over USB-C. The battery, solar panel and USB-C cable are not included
  description: The LOGGER charging a small battery from a solar panel over USB-C. The battery, solar panel and USB-C cable are not included
~~~
