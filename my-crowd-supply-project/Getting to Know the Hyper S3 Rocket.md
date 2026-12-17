# Getting to Know the HYPER S3 ROCKET

HYPER S3 ROCKET is a 20 × 33.5 mm ESP32-S3 board with charging, battery protection, battery monitoring, a 2 A regulator and a real-time clock built in. It was designed for school water rockets and works just as well in wearables, off-grid sensor nodes and your own products.

![HYPER S3 ROCKET functional pinout](getting-started/diagrams/Pinout/Hyper_S3_Rocket_Functional_Pinout_Diagram.png)

## Applications

- **Rockets and flight logging:** water and model rockets, with ±80 g motion sensing, altitude and 3D flight replay on the LOGGER.
- **Drones and rovers:** a small flight or control computer with data logging and a 2 A buck-boost regulator, more power than most boards this size.
- **Off-grid and solar IoT nodes:** solar charging, deep sleep and storage mode, which keeps a connected battery from draining on the shelf.
- **Wearables and motion tracking:** VR trackers, fall alerts and body motion capture, with a protected battery.

## The four versions

| Version | What it adds | Good for |
| :--- | :--- | :--- |
| **CHARGE** | The core board: charging, protection, fuel gauge, RTC, JST battery connector | Your own sensors, solar-powered nodes |
| **DATA** | CHARGE plus a 4-bit microSD holder | Logging your own sensors |
| **LOGGER** | DATA plus a ±80 g IMU, magnetometer and barometer, with wake on motion | Rockets, rides, motion and flights |
| **MODULE** | The core on a narrower, single-sided board with a `B+` battery pad | Soldering onto your own product |

![HYPER S3 ROCKET version guide](getting-started/diagrams/HYPER%20S3%20ROCKET%20Version%20Guide.png)

## What every board has

- **ESP32-S3-MINI-1-N8:** dual-core 240 MHz, Wi-Fi and Bluetooth LE, 8 MB flash.
- **BQ25188 charger:** USB-C or a 5 V solar panel, set over I²C for Li-ion, Li-Po or LiFePO4.
- **TPS631000 buck-boost:** 3.3 V at up to 2 A.
- <img src="getting-started/diagrams/Triple_Safety_Vault/Hyper_S3_Rocket_Triple_Safety_Vault_Emblem.png" alt="" height="24" align="center"> **Triple Safety Vault™:** double hardware safety (charger IC plus load switch lockout) and active monitoring, where firmware can lock out the battery with GPIO 21.
- **MAX17260 fuel gauge:** battery voltage, current and state of charge over I²C.
- **1S battery connection status** on GPIO 16: connected, reversed, or missing.
- **SiT1532 real-time clock** for accurate timestamps without a network.
- **Two I²C buses:** one for the onboard parts, and an external bus for your sensors with its own pull-ups. The external bus uses the ULP coprocessor's I²C pins, so your sensors can be read in low-power mode while the main cores sleep, without clashing with the onboard parts.
- **LEDs:** front red, green and blue (plus a rear red on DATA and LOGGER).

## LOGGER sensors

The LOGGER adds a 10-DoF sensor array on the back of the board, on the internal I²C bus:

- **ST LSM6DSV80X IMU:** 6-axis accelerometer (up to ±80 g) and gyroscope, with wake on motion.
- **Memsic MMC5603NJ magnetometer:** 3-axis compass, read through the IMU's sensor hub.
- **Goertek SPL07-003 barometer:** pressure and temperature, for height during flight.

I²C addresses for every onboard part are in the [pin allocation diagram](getting-started/diagrams/Pinout/Hyper_S3_Rocket_Pinout_GPIO-Allocation.png).

## Storage mode

Boards ship with the battery disconnected, so it neither drains nor charges until firmware sets **GPIO 21 high**. The examples do this at start-up.

## Inputs and outputs

- **16 edge pins:** GPIO 1–14 (touch, ADC, PWM and deep-sleep wake) plus UART Tx/Rx on GPIO 43/44. GPIO 1 and 2 are the external I²C bus.
- **SMD pads on the back:** GPIO 39–42 and 47 on every version. CHARGE and MODULE add GPIO 0, 17, 18, 21, 26, 33–38, 45 and 46, for 18 pads in total.

![HYPER S3 ROCKET GPIO allocation](getting-started/diagrams/Pinout/Hyper_S3_Rocket_Pinout_GPIO-Allocation.png)

## Board anatomy

Each version has a numbered guide to its parts, front and back:
[CHARGE](getting-started/diagrams/Anatomy/Hyper_S3_Rocket_CHARGE_Anatomy.png) ·
[DATA](getting-started/diagrams/Anatomy/Hyper_S3_Rocket_DATA_Anatomy.png) ·
[LOGGER](getting-started/diagrams/Anatomy/Hyper_S3_Rocket_LOGGER_Anatomy.png) ·
[MODULE](getting-started/diagrams/Anatomy/Hyper_S3_Rocket_MODULE_Anatomy.png)

## Next steps

- [Getting Started](getting-started/README.md): MicroPython, Arduino and ESP-IDF setup
- [Hardware Architecture & Specifications](HYPER-S3-ROCKET-Hardware-Architecture-Specifications.md): full details
