# HYPER S3 ROCKET: Hardware Architecture & Specifications

**A small ESP32-S3 board that looks after its own battery.**

*by [STEM FORGE](https://stemforge.com.au)*

---

HYPER S3 ROCKET puts charging, battery protection, battery monitoring, a 2 A regulator and a real-time clock on a 20 × 33.5 mm ESP32-S3 board. Four versions share the same core: CHARGE, DATA (adds microSD), LOGGER (adds microSD and 10-DoF motion sensing) and MODULE (a narrower, single-sided board to solder onto your own design).

This page describes the hardware. The schematics, PCB layout and bill of materials are not published.

## Contents

- [At a glance](#at-a-glance)
- [Processor and timing](#processor-and-timing)
- [Power](#power)
- [Battery protection: the Triple Safety Vault](#battery-protection-the-triple-safety-vault)
- [Battery monitoring](#battery-monitoring)
- [Low power](#low-power)
- [I/O](#io)
- [I²C buses](#ic-buses)
- [Storage](#storage)
- [Sensors (LOGGER)](#sensors-logger)
- [Board anatomy](#board-anatomy)
- [Pinout](#pinout)
- [Thermistors (NTC)](#thermistors-ntc)
- [Versions](#versions)
- [Certification](#certification)

## At a glance

| | |
| :--- | :--- |
| **Processor** | Espressif ESP32-S3-MINI-1-N8: dual-core Xtensa LX7 at 240 MHz, Wi-Fi, Bluetooth LE |
| **Memory** | 8 MB flash, no PSRAM |
| **Size and weight** | 20 × 33.5 mm, 4 g. MODULE 17.8 × 33.5 mm, 3 g |
| **PCB** | 6 layers, 1 oz copper on every layer, two unbroken ground planes |
| **Inputs** | USB-C and `VIN` (5 V nominal, up to 18 V), up to 1.1 A shared |
| **Charger** | TI BQ25188 power-path charger, I²C configurable, up to 1 A charge current |
| **Battery** | Single cell (1S) Li-ion, Li-Po or LiFePO4, up to 6 V on the battery input |
| **3.3 V output** | TI TPS631000 buck-boost: 2 A in buck mode, 1.5 A in boost mode |
| **Protection** | Triple Safety Vault: double hardware safety (charger IC, plus a TLV803E/TLV4031/TLV4021 lockout) and active monitoring |
| **Battery monitoring** | Analog Devices MAX17260 fuel gauge; battery connection status on GPIO 16 |
| **Timekeeping** | SiTime SiT1532 32.768 kHz oscillator |
| **GPIO** | 16 on the edge pins; SMD pads on the back: 5 (LOGGER, DATA) or 18 (CHARGE, MODULE) |
| **Storage** | 4-bit SDMMC microSD, up to 32 GB (DATA, LOGGER) |
| **Sensors** | LSM6DSV80X, MMC5603NJ, SPL07-003 (LOGGER) |
| **Deep sleep** | About 80 µA expected minimum |

## Processor and timing

- **ESP32-S3-MINI-1-N8**, a radio module certified for FCC, CE, ISED, TELEC, KCC and SRRC.
- **8 MB flash, no PSRAM.**
- **ULP coprocessor:** the ULP RISC-V or ULP FSM can sample sensors and wake the main cores from deep sleep.
- **SiTime SiT1532** 32.768 kHz MEMS oscillator on GPIO 15 drives the RTC, so timestamps stay accurate with no network. Rated ±100 ppm; measured at 6 ppm on one prototype.

## Power

### Inputs and charger (TI BQ25188)

- **USB-C** and **`VIN`** share up to 1.1 A of input current. `VIN` is 5 V nominal and tolerates up to 18 V; 5 V is the most efficient and runs coolest.
- **Solar:** a nominal 5 V panel on `VIN` or USB-C. The charger's input voltage and current regulation (VINDPM and IINDPM) holds the panel near its best operating point.
- **Charging:** up to 1 A, set over I²C for Li-ion, Li-Po or LiFePO4.
- **Battery optional:** the board runs from USB or solar alone.
- **Supplement mode:** when the input can't supply the load, the battery makes up the difference. The JST connector (CHARGE, DATA, LOGGER) is rated 2 A. The MODULE's `B+` pad handles up to 3 A when the charger's battery current limit is set to 3 A over I²C.

### 3.3 V regulator (TI TPS631000)

| Supply into the regulator | Mode | Continuous output |
| :--- | :--- | :--- |
| 3.0 V or more | Buck | 2.0 A |
| 2.7 V or more | Boost | 1.5 A |

- Output ripple below 20 mV, with a smooth buck-boost crossover.
- True load disconnect in shutdown and 8 µA quiescent current.
- Short-circuit protected: about 3 A peak current limit, thermal shutdown, output overvoltage (about 5.75 V) and input undervoltage lockout.
- The six-layer board keeps the regulator's switching noise to a small area.

## <img src="getting-started/diagrams/Triple_Safety_Vault/Hyper_S3_Rocket_Triple_Safety_Vault_Emblem.png" alt="" height="44" align="center"> Battery protection: the Triple Safety Vault™

The Triple Safety Vault is double hardware safety plus active monitoring. The charger IC and the load switch lockout protect the battery without firmware, and firmware can also lock it out with GPIO 21 (see [Battery monitoring](#battery-monitoring)).

![HYPER S3 ROCKET Triple Safety Vault](getting-started/diagrams/Triple_Safety_Vault/Hyper_S3_Rocket_Triple_Safety_Vault.png)

**Hardware safety 1: charger IC (BQ25188).**

- **Battery discharge overcurrent:** limit 0.5–3 A, set over I²C (default 1 A). Retries every 250 ms; after repeated faults, stays off until input power returns.
- **System rail short circuit:** below 0.86 V. Retries, then disconnects input and battery until power is reconnected.
- **Input overvoltage:** trips at about 18.5 V (25 V absolute maximum) and runs the board from the battery.
- **Battery undervoltage:** discharge cut-off, set over I²C from 2.0 to 3.0 V.
- **Charge control:** charge voltage and current regulation, termination and a safety timer (3, 6 or 12 hours).
- **Temperature:** with the 10k NTC, less charge current below 10 °C, lower charge voltage above 45 °C, paused below 0 °C or above 60 °C. Chip thermal regulation at 60–100 °C, shutdown at 150 °C.

**Hardware safety 2: load switch lockout.** A load switch controlled by a supervisor and two comparators, independent of firmware. It disconnects the battery both ways, so overvoltage and over-temperature are double-protected while charging too. Undervoltage acts on battery power only, so a flat cell can still recharge.

**Fault responses, both hardware layers:**

| Fault | Detected by | Response |
| :--- | :--- | :--- |
| Undervoltage | TI TLV803E supervisor (about 2.6 V, on battery power) | Battery disconnected |
| Overvoltage | TI TLV4031 comparator (about 4.6 V) | Battery disconnected (charge and discharge) |
| Over-temperature | TI TLV4021 comparator with a 100k NTC | Battery disconnected (charge and discharge) |
| Battery discharge overcurrent | BQ25188 (0.5–3 A) | Cut off, retried, then held off until input power returns |
| System rail short | BQ25188 (below 0.86 V) | Retried, then input and battery disconnected |
| 3.3 V output short | TPS631000 | About 3 A current limit, thermal shutdown |

### Storage mode

Boards ship with the battery disconnected, so it neither drains nor charges. **GPIO 21 high** connects it; **GPIO 21 low** locks it out. After a fault, set GPIO 21 high again once it clears. The board still runs from USB-C or `VIN` while the battery is disconnected.

### Input protection

- **Reverse polarity, input power:** 2 A Schottky diodes on `VIN` and USB. They also stop the two inputs back-feeding each other.
- **Reverse polarity, battery power:** a MOSFET stage on the battery input (JST or `B+`).
- **ESD:** TVS protection on `VUSB`, `D+`, `D−`, `VIN`, `VOUT` and the battery input. The GPIOs rely on the ESP32-S3's built-in ESD protection, and the microSD lines have none added.
- **One battery at a time:** on CHARGE, DATA and LOGGER the battery connects through the JST connector and the `B+` pad is not connected, so two batteries can't be connected at once. The MODULE has no JST connector and uses `B+`.

Always use a battery in a hard case to protect it from punctures. The protection circuit is not intended to be modified.

## Battery monitoring

Active monitoring, the third layer of the Triple Safety Vault.


- **MAX17260 fuel gauge** on the internal I²C bus (`0x36`): battery voltage, charge and discharge current through a 10 mΩ sense resistor, and state of charge.
- **1S battery connection status** on GPIO 16 (analog): firmware can tell whether the battery is connected correctly, reversed, or missing. Firmware thresholds for a single cell:

  | GPIO 16 reading | State | Battery |
  | :--- | :--- | :--- |
  | Below 1.7 V | Reversed | −4.2 to −2.5 V |
  | 1.7 to 2.3 V | No battery | none |
  | Above 2.3 V | Connected | 2.5 to 4.2 V |

  Average several readings: the sense network is high impedance.
  GPIO 16 is on ADC2, which can't be read while Wi-Fi is active.
- **Charger status and faults** from the BQ25188 over I²C, with its interrupt on GPIO 26.
- **Fuel gauge alert:** shares the lockout line, so once firmware sets its thresholds the MAX17260 can disconnect the battery itself.

## Low power

- About **80 µA** expected minimum current in deep sleep.
- GPIO 1–14 are on the RTC domain, so they can wake the board and be used by the ULP coprocessor.
- On the LOGGER, the IMU's interrupt reaches GPIO 0, so motion can wake the board.

## I/O

- **16 edge GPIOs:** GPIO 1–14 (RTC domain, up to 12 touch and 12 ADC channels) and UART Tx/Rx on GPIO 43/44. All 16 support PWM from the main cores.
- GPIO 1 and 2 carry the external I²C pull-ups, so they give up touch and ADC. GPIO 13 and 14 have no pull-ups.
- **SMD pads** on the back, for hand soldering:
  - Every version: GPIO 39, 40, 41, 42 and 47.
  - CHARGE and MODULE also: GPIO 0, 17, 18, 21, 26, 33–38, 45 and 46, making 18 in total.
  - On DATA and LOGGER, take care that wires on the pads don't obstruct the microSD holder.
  - GPIO 39–42 can be used for JTAG after a permanent eFuse setting in the ESP32-S3.
- **LEDs:** front red (GPIO 26, lights when low, shared with the charger interrupt), front green (GPIO 45), front blue (GPIO 48), and rear red (GPIO 46, DATA and LOGGER).
- **Buttons:** BOOT (GPIO 0) and RESET (EN).

## I²C buses

| Bus | Pins | Use |
| :--- | :--- | :--- |
| Internal | GPIO 17 (SCL), GPIO 18 (SDA), 10k pull-ups | Charger, fuel gauge and LOGGER sensors |
| External | GPIO 1 (SDA), GPIO 2 (SCL), onboard pull-ups | Your own sensors. Matches the ULP's hardware I²C pins, so the ULP can read them while the main cores sleep |

Keeping the onboard parts on their own bus avoids address clashes with your sensors.

**Bus speed:** the BQ25188 and MAX17260 are rated for 400 kHz, so 400 kHz is the default. On earlier prototypes, which did not have the fuel gauge, the internal bus ran at 1 MHz with no errors across five boards (IMU accelerometer and gyroscope together at 3840 Hz each, barometer at 128 Hz, magnetometer at 255 Hz). These are bench results, not guaranteed limits.

## Storage

- **Flash:** 8 MB on the module (every version).
- **microSD (DATA, LOGGER):** push-push holder on the native 4-bit SDMMC bus (GPIO 33–38), cards up to 32 GB. Pull-ups on CMD and DAT0–3. Card not included.

## Sensors (LOGGER)

| Sensor | Part | Notes |
| :--- | :--- | :--- |
| IMU | ST LSM6DSV80X | Accelerometer up to ±80 g and gyroscope, `0x6B`. Interrupt to GPIO 0 for wake on motion |
| Magnetometer | Memsic MMC5603NJ | Connected through the IMU's sensor hub. Answers at `0x30` only in pass-through mode |
| Barometer | Goertek SPL07-003 | Pressure and temperature, `0x76` |

Together they form a 10-DoF array on the internal I²C bus, mounted on the back of the board.

## Board anatomy

Numbered guides to the parts on the front and back of each version.

| CHARGE | DATA |
| :---: | :---: |
| ![CHARGE anatomy](getting-started/diagrams/Anatomy/Hyper_S3_Rocket_CHARGE_Anatomy.png) | ![DATA anatomy](getting-started/diagrams/Anatomy/Hyper_S3_Rocket_DATA_Anatomy.png) |
| **LOGGER** | **MODULE** |
| ![LOGGER anatomy](getting-started/diagrams/Anatomy/Hyper_S3_Rocket_LOGGER_Anatomy.png) | ![MODULE anatomy](getting-started/diagrams/Anatomy/Hyper_S3_Rocket_MODULE_Anatomy.png) |

## Pinout

![HYPER S3 ROCKET functional pinout](getting-started/diagrams/Pinout/Hyper_S3_Rocket_Functional_Pinout_Diagram.png)

### Edge pins

20 castellated pins, numbered from the top left down the left edge, then up the right edge.

| Pin | Signal | Pin | Signal |
| :---: | :--- | :---: | :--- |
| 1 | GPIO 1 (external I²C SDA) | 20 | GPIO 9 |
| 2 | GPIO 2 (external I²C SCL) | 19 | GPIO 10 |
| 3 | GPIO 3 | 18 | GPIO 11 |
| 4 | GPIO 4 | 17 | GPIO 12 |
| 5 | GPIO 5 | 16 | GPIO 13 |
| 6 | GPIO 6 | 15 | GPIO 14 |
| 7 | GPIO 7 | 14 | GPIO 43 (Tx) |
| 8 | GPIO 8 | 13 | GPIO 44 (Rx) |
| 9 | `B+` | 12 | `VOUT` |
| 10 | `VIN` | 11 | `GND` |

### Power pins

| Pin | Notes |
| :--- | :--- |
| `VOUT` (12) | 3.3 V, up to 2 A (1.5 A in boost mode) |
| `VIN` (10) | 5 V nominal, up to 18 V |
| `B+` (9) | MODULE only: battery input, up to 3 A, up to 6 V. Not connected on CHARGE, DATA and LOGGER |
| `GND` (11) | Ground |

### GPIO allocation

![HYPER S3 ROCKET GPIO allocation](getting-started/diagrams/Pinout/Hyper_S3_Rocket_Pinout_GPIO-Allocation.png)

| GPIO | Function | Notes |
| :--- | :--- | :--- |
| 0 | BOOT button; IMU interrupt (LOGGER) | 10k pull-up. Pad on CHARGE and MODULE |
| 1–14 | Edge pins | RTC domain. GPIO 1/2 are the external I²C bus |
| 15 | RTC clock, 32.768 kHz | From the SiT1532 |
| 16 | Battery connection status | Analog |
| 17 / 18 | Internal I²C SCL / SDA | 10k pull-ups. Pads on CHARGE and MODULE |
| 19 / 20 | USB D− / D+ | Native USB and JTAG, 90 Ω differential |
| 21 | Load switch enable | High switches the battery rail on. Pad on CHARGE and MODULE |
| 22–25, 27–32 | Not available | 22–25 don't exist on the ESP32-S3; 27–32 are used by the module's flash |
| 26 | Charger interrupt and front red LED | LED lights when low. Pad on CHARGE and MODULE |
| 33–38 | microSD (DAT2, DAT3, CMD, CLK, DAT0, DAT1) | DATA and LOGGER. Pads on CHARGE and MODULE |
| 39–42 | SMD pads | Every version |
| 43 / 44 | UART Tx / Rx | Edge pins 14 and 13 |
| 45 | Front green LED | Pad on CHARGE and MODULE |
| 46 | Rear red LED | DATA and LOGGER. Pad on CHARGE and MODULE |
| 47 | SMD pad | Every version |
| 48 | Front blue LED | |

## Thermistors (NTC)

| NTC | Used by | Purpose |
| :--- | :--- | :--- |
| 10k | BQ25188 charger | Charge temperature regulation |
| 100k | TLV4021 comparator | Over-temperature lockout of the battery rail |

- **CHARGE, DATA and LOGGER** have 0402 chip NTCs fitted (10k beta 3450, 100k beta 3950). To sense the battery directly, remove them and fit thin-film NTCs (beta 3435) in the 2.0 mm through-holes.
- **MODULE** has no chip NTCs. Fit your own 10k and 100k thin-film NTCs (beta 3435); the protection depends on them.

## Versions

| | CHARGE | DATA | LOGGER | MODULE |
| :--- | :--- | :--- | :--- | :--- |
| **Firmware as shipped** | MicroPython | MicroPython | Flight logging and 3D replay | MicroPython |
| **Battery connection** | JST PH, 2 A | JST PH, 2 A | JST PH, 2 A | `B+` pad, 3 A |
| **Chip NTCs fitted** | Yes | Yes | Yes | No |
| **Breadboard through-holes** | Yes | Yes | Yes | No |
| **microSD** | No | Yes | Yes | No |
| **Rear red LED** | No | Yes | Yes | No |
| **10-DoF sensors** | No | No | Yes | No |
| **SMD GPIO pads** | 18 | 5 | 5 | 18 |
| **Size (mm)** | 20 × 33.5 × 10.5 | 20 × 33.5 × 10.5 | 20 × 33.5 × 10.5 | 17.8 × 33.5 × 5 |
| **Weight** | 4 g | 4 g | 4 g | 3 g |

All versions have castellated edges. Pin headers, batteries and microSD cards are not included.

## Certification

HYPER S3 ROCKET is a development board and is not certified to any industry standard. The ESP32-S3-MINI-1 radio module carries its own certification. A product built on the board needs its own assessment and certification.
