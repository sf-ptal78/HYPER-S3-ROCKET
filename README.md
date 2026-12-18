# HYPER S3 ROCKET

**A small ESP32-S3 board that looks after its own battery.**

20 × 33.5 mm · USB-C and solar charging · 2 A 3.3 V rail · hardware battery lockout · fuel gauge · real-time clock · optional microSD and ±80 g 10-DoF motion sensing

*by [STEM FORGE](https://stemforge.com.au)*

---

HYPER S3 ROCKET is an ESP32-S3 development board with charging, battery protection, battery monitoring, regulation and timekeeping built in. Plug in USB-C or a solar panel, add the single-cell battery you choose, and the board gives your project a steady 3.3 V at up to 2 A. The battery tops up the supply when the input can't keep up.

It started as a flight logger for school water rockets and suits any small, battery-powered project: wearables, off-grid sensor nodes, ride and motion logging, and products of your own.

- **Triple Safety Vault™:** double hardware safety (charger IC plus load switch lockout) and active monitoring, where firmware can lock out the battery with GPIO 21.
- **Fuel gauge.** A MAX17260 reports battery voltage, current and state of charge over I²C.
- **Battery connection status.** GPIO 16 tells your firmware whether the battery is connected correctly, reversed, or missing.
- **Storage mode.** Boards ship with the battery disconnected, so it neither drains nor charges. Firmware connects it with GPIO 21.
- **Low-power ready.** About 80 µA expected in deep sleep, with GPIO 1–14 on the RTC domain for wake-up and the ULP coprocessor.

Full details: [Hardware Architecture & Specifications](my-crowd-supply-project/HYPER-S3-ROCKET-Hardware-Architecture-Specifications.md)

<p align="center">
  <img src="my-crowd-supply-project/getting-started/diagrams/Functional_Blocks/Hyper-S3-Rocket-Function-Block-Diagram.png" alt="HYPER S3 ROCKET functional block diagram" width="800">
</p>

## Contents

- [At a glance](#at-a-glance)
- [Versions](#versions)
- [Power and protection](#power-and-protection)
- [Pinout](#pinout)
- [I²C buses and onboard devices](#ic-buses-and-onboard-devices)
- [Quick start](#quick-start)
- [Repository guide](#repository-guide)
- [Licence and copyright](#licence-and-copyright)

## At a glance

| | |
| :--- | :--- |
| **Processor** | ESP32-S3-MINI-1-N8: dual-core 240 MHz, Wi-Fi, Bluetooth LE, 8 MB flash, no PSRAM |
| **Size** | 20 × 33.5 mm (MODULE 17.8 × 33.5 mm), 6-layer PCB with two unbroken ground planes |
| **Weight** | 4 g (MODULE 3 g) |
| **Inputs** | USB-C and `VIN` (5 V nominal, up to 18 V), up to 1.1 A shared |
| **Battery** | Single cell (1S) Li-ion, Li-Po or LiFePO4. Not included |
| **Charger** | TI BQ25188, I²C configurable, charge current up to 1 A |
| **3.3 V output** | TI TPS631000 buck-boost: 2 A with 3.0 V or more in, 1.5 A with 2.7 V or more in |
| **Battery protection** | Triple Safety Vault: double hardware safety (charger IC, plus a TLV803E/TLV4031/TLV4021 lockout) and active monitoring |
| **Battery monitoring** | MAX17260 fuel gauge (voltage, current, state of charge) and battery connection status on GPIO 16 |
| **Timekeeping** | SiTime SiT1532 32.768 kHz RTC oscillator, rated ±100 ppm (measured 6 ppm on one prototype) |
| **GPIO** | 16 on the edge pins (GPIO 1–14, UART Tx/Rx on 43/44), plus SMD pads on the back: 5 on LOGGER and DATA, 18 on CHARGE and MODULE |
| **Storage** | 4-bit SDMMC microSD holder, up to 32 GB (DATA and LOGGER). Card not included |
| **Sensors** | LSM6DSV80X ±80 g IMU, MMC5603NJ magnetometer, SPL07-003 barometer (LOGGER), with wake on motion |
| **LEDs** | Front red, green and blue on every version, plus a rear red on DATA and LOGGER |
| **Deep sleep** | About 80 µA expected minimum |
| **Programming** | Arduino, MicroPython or ESP-IDF |

This is a development board and is not certified to any industry standard.

## Versions

| | CHARGE | DATA | LOGGER | MODULE |
| :--- | :--- | :--- | :--- | :--- |
| **Best for** | Your own sensors | Logging your sensors | Motion and flights | Your own product |
| **Firmware as shipped** | MicroPython | MicroPython | Flight logging and 3D replay | MicroPython |
| **Battery connection** | JST PH (2 A) | JST PH (2 A) | JST PH (2 A) | `B+` pad (3 A) |
| **Onboard chip thermistors** | Yes | Yes | Yes | No, fit your own |
| **Breadboard through-holes** | Yes | Yes | Yes | No |
| **microSD** | No | Yes | Yes | No |
| **Rear red LED** | No | Yes | Yes | No |
| **10-DoF sensors** | No | No | Yes | No |
| **SMD GPIO pads** | 18 | 5 | 5 | 18 |
| **Size (mm)** | 20 × 33.5 × 10.5 | 20 × 33.5 × 10.5 | 20 × 33.5 × 10.5 | 17.8 × 33.5 × 5 |

Every version has castellated edges for soldering onto your own board. Pin headers, batteries and microSD cards are not included.

<p align="center">
  <img src="my-crowd-supply-project/getting-started/diagrams/HYPER%20S3%20ROCKET%20Version%20Guide.png" alt="HYPER S3 ROCKET version guide" width="800">
</p>

## Power and protection

### Power

- **Inputs:** USB-C, or a 5 V nominal solar panel on `VIN` (up to 18 V). The BQ25188 tracks the panel's best operating point.
- **Charging:** set over I²C for Li-ion, Li-Po or LiFePO4, up to 1 A. A battery is optional; the board runs from USB or solar alone.
- **Battery supplement:** when the input can't supply the load, the battery adds to it. The JST connector is rated 2 A; the MODULE's `B+` pad handles up to 3 A.
- **3.3 V rail:** TPS631000 buck-boost, under 20 mV ripple, 2 A in buck mode and 1.5 A in boost mode.

### <img src="my-crowd-supply-project/getting-started/diagrams/Triple_Safety_Vault/Hyper_S3_Rocket_Triple_Safety_Vault_Emblem.png" alt="" height="40" align="center"> Triple Safety Vault

The Triple Safety Vault is double hardware safety plus active monitoring:

1. **Hardware safety 1, charger:** the BQ25188 protects the cell on charge and discharge.
2. **Hardware safety 2, load switch:** disconnects the battery on faults, charging or discharging, without firmware.
3. **Active monitoring:** firmware reads the battery and can lock it out with GPIO 21 low.

<p align="center">
  <img src="my-crowd-supply-project/getting-started/diagrams/Triple_Safety_Vault/Hyper_S3_Rocket_Triple_Safety_Vault.png" alt="HYPER S3 ROCKET Triple Safety Vault: double hardware safety plus active monitoring" width="800">
</p>

- **Storage mode and firmware lockout:** GPIO 21 high connects the battery, low disconnects it. While disconnected it neither drains nor charges. After a lockout, set GPIO 21 high again once the fault clears.
- **Reverse polarity:** Schottky diodes on `VIN` and USB, and a MOSFET stage on the battery input.
- **ESD protection:** on USB (`VUSB`, `D+`, `D−`), `VIN`, `VOUT` and the battery input. The GPIOs rely on the ESP32-S3's built-in protection.
- **Battery input:** up to 4.6 V (6 V tolerant) on the JST connector and `B+` pad. Single-cell batteries only.
- **Dual Thermal Safety:** Dual NTC thermistors for independent thermal monitoring covers both charge and discharge and cuts the rail on over-temperature. (Note: 10k NTC is monitored during charge only).

Always use a battery in a hard case to protect it from punctures.

## Pinout

<p align="center">
  <img src="my-crowd-supply-project/getting-started/diagrams/Pinout/Hyper_S3_Rocket_Functional_Pinout_Diagram.png" alt="HYPER S3 ROCKET functional pinout" width="800">
</p>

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
| 9 | `B+` (MODULE only) | 12 | `VOUT` 3.3 V |
| 10 | `VIN` | 11 | `GND` |

GPIO 1–14 are on the RTC domain: up to 12 touch and 12 ADC channels, deep-sleep wake and ULP access. All 16 edge GPIOs support PWM from the main cores.

<p align="center">
  <img src="my-crowd-supply-project/getting-started/diagrams/Pinout/Hyper_S3_Rocket_Pinout_GPIO-Allocation.png" alt="HYPER S3 ROCKET GPIO allocation" width="800">
</p>

### Onboard signals

| GPIO | Function |
| :--- | :--- |
| 0 | BOOT button; IMU interrupt for wake on motion (LOGGER) |
| 15 | 32.768 kHz RTC clock |
| 16 | Battery connection status (analog) |
| 17 / 18 | Internal I²C SCL / SDA |
| 19 / 20 | USB D− / D+ |
| 21 | Load switch enable (battery rail on/off) |
| 26 | Charger interrupt and front red LED (LED lights when low) |
| 33–38 | microSD, 4-bit SDMMC (DATA, LOGGER) |
| 39–42, 47 | SMD pads, every version |
| 45 | Front green LED |
| 46 | Rear red LED (DATA, LOGGER) |
| 48 | Front blue LED |

On CHARGE and MODULE, GPIO 0, 17, 18, 21, 26, 33–38, 45 and 46 are also brought out to SMD pads on the back.

## I²C buses and onboard devices

| Bus | Pins | Use |
| :--- | :--- | :--- |
| Internal | GPIO 17 (SCL), GPIO 18 (SDA), 10k pull-ups | Charger, fuel gauge and LOGGER sensors |
| External | GPIO 1 (SDA), GPIO 2 (SCL), onboard pull-ups | Your own sensors. Matches the ULP's hardware I²C pins |

| Device | Function | Address | Versions |
| :--- | :--- | :--- | :--- |
| TI BQ25188 | Charger and power path | `0x6A` | All |
| Analog Devices MAX17260 | Fuel gauge | `0x36` | All |
| ST LSM6DSV80X | ±80 g accelerometer and gyroscope | `0x6B` | LOGGER |
| Memsic MMC5603NJ | Magnetometer, behind the IMU's sensor hub | `0x30` (pass-through only) | LOGGER |
| Goertek SPL07-003 | Barometer and temperature | `0x76` | LOGGER |

## Quick start

CHARGE, DATA and MODULE ship with MicroPython. The LOGGER ships with flight logging and 3D replay firmware. See [Getting Started](my-crowd-supply-project/getting-started/README.md).

This Arduino sketch switches on the battery rail, checks the internal I²C bus and prints the battery voltage and current from the fuel gauge.

```cpp
#include <Wire.h>

const int I2C_SDA = 18, I2C_SCL = 17;
const int BATTERY_RAIL_EN = 21;          // HIGH switches the battery rail on
const uint8_t BQ25188 = 0x6A, MAX17260 = 0x36;

uint16_t readReg16(uint8_t addr, uint8_t reg) {
  Wire.beginTransmission(addr);
  Wire.write(reg);
  Wire.endTransmission(false);
  Wire.requestFrom(addr, (uint8_t)2);
  return Wire.read() | (Wire.read() << 8);
}

bool present(uint8_t addr) {
  Wire.beginTransmission(addr);
  return Wire.endTransmission() == 0;
}

void setup() {
  Serial.begin(115200);
  pinMode(BATTERY_RAIL_EN, OUTPUT);
  digitalWrite(BATTERY_RAIL_EN, HIGH);   // leave storage mode
  Wire.begin(I2C_SDA, I2C_SCL, 400000);
  delay(500);
  Serial.printf("BQ25188 charger: %s\n", present(BQ25188) ? "found" : "missing");
  Serial.printf("MAX17260 fuel gauge: %s\n", present(MAX17260) ? "found" : "missing");
}

void loop() {
  float volts = readReg16(MAX17260, 0x19) * 78.125e-6;                // VCell
  float milliamps = (int16_t)readReg16(MAX17260, 0x1C) * 0.15625;     // Current, 10 mΩ sense
  Serial.printf("Battery: %.3f V, %.1f mA\n", volts, milliamps);
  delay(1000);
}
```

## Repository guide

| Folder | Contents |
| :--- | :--- |
| [`Firmware/Examples`](Firmware/Examples) | Arduino and MicroPython examples |
| [`my-crowd-supply-project`](my-crowd-supply-project) | Specifications, getting started guides, diagrams and Crowd Supply material |
| [`manufacturing`](manufacturing) | 3D-printable enclosure |
| [`fault-finding`](fault-finding) | Troubleshooting guide |
| [`support`](support) | Support resources |
| [`licensing`](licensing) | Licensing details |

## Licence and copyright

- **Firmware examples:** Apache License 2.0 (see [`LICENSE`](LICENSE)). The licence covers only the example files in this repository.
- **LOGGER software:** closed source. It is delivered to supported boards by encrypted over-the-air update and licensed to the board it is delivered to. To the extent permitted by law, you may not copy, extract, redistribute or reverse engineer it. You can run your own firmware on any board.
- **Hardware design:** the schematics, PCB layout, component placement and layer stack-up are proprietary. Copyright © 2026 STEM FORGE. All rights reserved. Cloning or reverse engineering the board is prohibited. **Exception:** the MODULE footprint published in [`manufacturing`](manufacturing) may be used in your own PCB designs to mount HYPER S3 ROCKET modules. It grants no right to copy or manufacture the module itself.
- **Trademarks:** STEMFORGE™, HYPER S3 ROCKET™ and the associated logos are trademarks of STEM FORGE.
