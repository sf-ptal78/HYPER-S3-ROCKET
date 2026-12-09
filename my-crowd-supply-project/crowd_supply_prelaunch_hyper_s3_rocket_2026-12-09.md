<!--
Project name: HYPER S3 ROCKET
Project teaser: A 3–4 g ESP32 board for VR, rockets, off-grid and wearables, with solar charging, a double safety vault and up to 2 A power
Video: images/Hyper_S3_Rocket_preview_v96_1080p.mp4, linked from its thumbnail images/prelaunch_video_thumbnail_1080p.jpg (Crowd Supply can swap this for an embedded player)
Images: files in images/ (placement below is a suggestion)
-->

## Powerful, Protected, Precise, Portable: The ESP32-S3 Board for Demanding Projects

**Up to 2 A, a hardware battery safety vault, optional ±80 g 10-DoF motion sensing and MicroSD; includes a real-time clock, in a 20 × 33.5 mm package.**

[![Watch the HYPER S3 ROCKET pre-launch video](images/prelaunch_video_thumbnail_1080p.jpg)](images/Hyper_S3_Rocket_preview_v96_1080p.mp4)

**HYPER S3 ROCKET** is a small ESP32-S3 board that looks after its own battery. Add the optional motion sensors and microSD, and it logs rockets and rides, or can transmit the movement of anything else, such as VR trackers.

**Sign up for campaign updates on this page to hear the moment HYPER S3 ROCKET launches.**

### How Does It Work?

Plug in USB-C or connect a solar panel, add the battery you choose, and the board gives your project a steady 3.3 V. The battery covers the rest when the input can't keep up. The ESP32-S3 runs your code, with Wi-Fi and Bluetooth LE to send results wherever you need them. On the LOGGER, onboard sensors record how the board moves.

![The LOGGER board, front and back, on a white background](images/Hyper_S3_Rocket_LOGGER_Prototype_V3.jpg)

*The LOGGER, front (left) and back (right).*

### Designed to Protect Your Battery

Mistakes happen: your code can crash, or a power lead can go in backwards. Two layers of protection guard the cell, one of them independent of your firmware, and every power input has reverse-polarity protection. The board disconnects the battery if its voltage drops too low, the temperature sensor reads too hot, or the output is shorted or draws too much current. Note: always use a hard case to help protect your battery from punctures.

### Small Enough to Fly or Wear

The board fits in a rocket nose cone or a wearable. Castellated edges let you solder it onto your own design.

![A LOGGER board with a small battery, and a red 3D-printed enclosure, shown from the top and side](images/logger_enclosure_top_and_side.jpg)

*The LOGGER with a small battery (left) and an example 3D-printed enclosure (right), from the top and side. The battery and pin headers are not included. The enclosure is a free download to print yourself.*

### Built for Precision

Six circuit board layers are designed to keep electrical switching noise contained, and a real-time clock keeps sensor readings aligned. The board can also measure battery voltage and discharge current, giving you per-flight fuel sensing (discharge measurements only).

## Applications

HYPER S3 ROCKET began with a school problem: student teams launch water rockets and argue about how high theirs went. Put a LOGGER in the nose cone and the argument ends, because the flight is recorded and can be replayed in 3D on a phone.

The same board goes much further. With a protected battery, solar charging and optional motion sensing, it suits wearables, farm sensors, industrial monitoring and interactive devices, anywhere a small, tough, battery-powered ESP32-S3 is needed.

### What Can You Build?

- **Flight and ride logging:** water rockets, roller coasters, drones and rovers
- **Off-grid, solar-powered IoT nodes:** bee hives, weather stations, gate sensors, water meters, tank levels and electric fence alarms for precision agriculture
- **Wearables and VR trackers:** wrist watch, body motion capture and fall alerts
- **Industrial monitoring:** shipping crate recorder, pump monitors and machine vibration
- **Interactive devices:** MIDI drum machine, macro keypad and motion controller

---

## Features and Specifications

### All Versions

**Power**
- USB-C and `VIN` solar input: 5 V nominal, up to 18.5 V at low current, 23 V maximum. Up to 1.1 A input, shared between them
- BQ25188 charger, I²C configurable, for single-cell Li-ion, Li-Po or LiFePO4
- 3.3 V buck-boost output: up to 2 A with 3.0 V or more in, 1.5 A with 2.7 V or more in
- Battery supplements a weak input. The JST connectors are rated for 2 A; the MODULE's `B+` pad handles up to 3 A discharge when the charger's battery current limit is set to 3 A over I²C

**Protection**
- Double safety vault: charger protection, plus a separate eFuse, supervisor and comparator independent of firmware
- Undervoltage, overvoltage, overcurrent and over-temperature lockout
- Reverse-polarity protection on every power input (MOSFETs and Schottky diodes), and ESD protection on USB, `VIN`, `VOUT` and the battery input

**Precision**
- ESP32-S3-MINI-1-N8: dual-core 240 MHz, Wi-Fi, Bluetooth LE (certification held by the radio module), 8 MB flash, no PSRAM
- SiTime SiT1532 RTC oscillator, rated ±100 ppm (measured 6 ppm on one prototype)
- Battery voltage and discharge-current sensing on one analog line
- 16 external GPIOs (GPIO 1–14 plus UART Tx/Rx on GPIO 43/44), plus SMD GPIO pads on the back: 5 on the LOGGER and DATA, 15 on the CHARGE and MODULE
- Six-layer PCB with 1 oz copper and two unbroken ground planes
- Program in Arduino, MicroPython or ESP-IDF

**Portability**
- 20 × 33.5 mm and 3–4 g (the MODULE is narrower, 17.8 mm; see the comparison table)
- Castellated edges on every version, to solder onto your own design
- Breadboard through-holes on all but the MODULE (pin headers not supplied)

Note, this is a development board and is not certified to any industry standard.

### Motion Sensing (LOGGER)

The LOGGER carries a 10-DoF sensor set: LSM6DSV80X IMU (±80 g), MMC5603NJ magnetometer and SPL07-003 barometer.

### Compare the Four Versions

![Renders of the four HYPER S3 ROCKET versions, front and back](images/1-four-versions.jpg)

*Renders of the four versions, front (top row) and back (bottom row). From left: CHARGE, DATA, LOGGER and MODULE.*

| | CHARGE | DATA | LOGGER | MODULE |
| :------------------ | :------------------------- | :------------------------- | :------------------------- | :------------------------- |
| **Best for** | Your own sensors | Logging your sensors | Motion and flights | Your own product |
| **Firmware as shipped** | MicroPython | MicroPython | Flight logging and 3D replay¹ | MicroPython |
| **Battery connection** | JST | JST | JST | `B+` pad |
| **Onboard chip thermistors** | Yes | Yes | Yes | No² |
| **Breadboard through-holes** | Yes | Yes | Yes | No |
| **microSD (4-bit SDMMC, up to 32 GB)** | No | Yes | Yes | No |
| **Rear red LED** | No | Yes | Yes | No |
| **10-DoF sensors** | No | No | Yes | No |
| **Width (mm / in)** | 20 / 0.79 | 20 / 0.79 | 20 / 0.79 | 17.8 / 0.70 |
| **Length (mm / in)** | 33.5 / 1.32 | 33.5 / 1.32 | 33.5 / 1.32 | 33.5 / 1.32 |
| **Height (mm / in)** | 10.5 / 0.41 | 10.5 / 0.41 | 10.5 / 0.41³ | 5 / 0.20 |
| **Weight (g / oz)** | 4 / 0.14 | 4 / 0.14 | 4 / 0.14 | 3 / 0.11 |

*¹ With free online updates for one year.*<br>
*² Fit your own thin-film NTC thermistors (10 kΩ and 100 kΩ, beta 3435) for temperature protection.*<br>
*³ With a small 200 mAh battery, LOGGER is 12.5 mm (0.49 in) thick and about 10 g (0.35 oz).*

Battery, microSD card and pin headers are not included.

### How It Compares

Here is how HYPER S3 ROCKET compares with four popular ESP32-S3 boards on power, battery protection, sensing, storage and timekeeping.

| Spec | **HYPER S3 ROCKET**&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | [Adafruit ESP32-S3 Feather](https://www.adafruit.com/product/5477)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | [Seeed XIAO ESP32-S3](https://wiki.seeedstudio.com/xiao_esp32s3_getting_started/)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | [Unexpected Maker FeatherS3[D]](https://core-electronics.com.au/catalog/product/view/sku/CE10241) | [SparkFun Thing Plus ESP32-S3](https://www.sparkfun.com/products/24408)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Developer** ~info | STEM FORGE ~info | Adafruit ~info | Seeed Studio ~info | Unexpected Maker ~info | SparkFun ~info |
| **Form factor** ~info | LOGGER, DATA, CHARGE (through-hole): MODULE (castellated) ~info | Feather ~info | XIAO ~info | Feather ~info | Thing Plus (Feather footprint) ~info |
| **Size (mm)** | 20 × 33.5 (MODULE 17.8 wide) ~warning | 52.3 × 22.7 × 7.2 ~danger | 21 × 17.8 ~success | 52.3 × 22.9 ~danger | about 65 × 23 ~danger |
| **Weight** | 3–4 g ~success | 6.3 g ~warning | 3 g ~success | 4.2 g ~success | Not listed ~active |
| **Flash / PSRAM** | 8 MB / none ~warning | 4 MB / 2 MB ~danger | 8 MB / 8 MB ~success | 16 MB / 8 MB ~success | 4 MB / 2 MB ~danger |
| **External GPIO** | 16 + 5 SMD (LOGGER, DATA) + 15 SMD (CHARGE, MODULE) ~success | 20 ~success | 11 + 4 SMD ~warning | 21 ~success | 21 ~success |
| **Radio certification** | Radio module certified (FCC, CE, ISED, TELEC, KCC, SRRC) ~success | Radio module certified (FCC, CE, ISED, TELEC, KCC, SRRC) ~success | Radio certified assembled (FCC, TELEC) ~warning | No ~danger | Radio module certified (FCC, CE, ISED, TELEC, KCC, SRRC) ~success |
| **Charging inputs** | USB-C and Solar ~success | USB-C ~warning | USB-C ~warning | USB-C ~warning | USB-C ~warning |
| **Charge current** | Configurable, up to 1 A ~success | Not listed ~active | 50 mA (Plus: 100 mA) ~danger | Not listed ~active | about 214 mA ~warning |
| **3.3 V regulator** | 2000 mA (max) buck-boost ~success | 500 mA peak + 600 mA switchable ~warning | up to 700 mA ~warning | 2 × 700 mA LDO ~warning | 500 mA ~danger |
| **Hardware battery protection** | Two layers (charge and discharge): charger IC ( UVLO, Over-Current limiting, OVLO, NTC) + eFuse, Supervisor, Comparator (OVLO, OCLO, UVLO, NTC) ~success | LiPo charging; no protection listed ~danger | Charge side only (input OVP) ~warning | LiPo charging; no protection listed ~danger | Charge side only (input UVLO) ~warning |
| **Additional safety** | Reverse polarity on all power inputs; ESD on USB D+/D−, VIN, VOUT and battery; 18 V tolerance on VIN and battery inputs ~success | Not listed ~active | Not listed ~active | Not listed ~active | Not listed ~active |
| **Battery gauge** | Voltage and discharge-current sensing ~warning | MAX17048 ~success | No ~danger | I²C fuel gauge ~success | MAX17048 ~success |
| **microSD** | 4-bit SDMMC (DATA, LOGGER) ~success | No ~danger | 1-bit SPI (Sense version only) ~warning | No ~danger | 4-bit SDMMC ~success |
| **Motion sensors** | ±80 g 10-DoF (LOGGER) ~success | No ~danger | No ~danger | No ~danger | No ~danger |
| **Real-time clock** | SiT1532 MEMS RTC ~success | No ~danger | No ~danger | No ~danger | No ~danger |
| **Castellated edges** | Yes, all versions ~success | No ~danger | Yes ~success | No ~danger | No ~danger |

Green = best · yellow = good · red = poor · grey = not listed · blue = information only. *"Not listed" means the page does not state it, not that the board lacks it. Specs are from each maker's product page.*

## Open Source

### Open Examples, Protected Design

HYPER S3 ROCKET is not open-source hardware. The firmware examples are open; the board design and LOGGER software are not.

- **Firmware examples:** Apache-2.0. Browse the [Arduino and MicroPython examples on GitHub](https://github.com/sf-ptal78/HYPER-S3-ROCKET/tree/main/Firmware/Examples).
- **Schematics, layout and bill of materials:** not published. The design is proprietary and may not be copied, cloned or reverse engineered.
- **LOGGER software:** closed, delivered by encrypted over-the-air update and licensed to your board. This protects the integrity of the STEMFORGE Rockets & Engineering Challenge competitive events. You can run your own firmware on any board.

![A LOGGER board charging a small battery from a solar panel; the battery and panel are not included](images/solar_logger_white.jpg)

*The LOGGER charging a small battery from a solar panel over USB-C. The battery, solar panel and USB-C cable are not included.*

### Support & Documentation

- **Documentation:** Read the [hardware architecture and specifications](https://github.com/sf-ptal78/HYPER-S3-ROCKET/blob/main/my-crowd-supply-project/HYPER-S3-ROCKET-Hardware-Architecture-Specifications.md), and view the [pinout diagram](https://github.com/sf-ptal78/HYPER-S3-ROCKET/blob/main/my-crowd-supply-project/getting-started/images/Hyper_S3_Rocket_Functional_Pinout_Diagram_2.png) and [functional block diagram](https://github.com/sf-ptal78/HYPER-S3-ROCKET/blob/main/my-crowd-supply-project/getting-started/images/Hyper-S3-Rocket-Functional-Block-Diagram.png).
- **Contributing:** [Open an issue](https://github.com/sf-ptal78/HYPER-S3-ROCKET/issues) with questions about the example firmware, or [submit a pull request](https://github.com/sf-ptal78/HYPER-S3-ROCKET/pulls) to suggest changes.

---

**Sign up for campaign updates on this page to hear the moment HYPER S3 ROCKET launches.**
