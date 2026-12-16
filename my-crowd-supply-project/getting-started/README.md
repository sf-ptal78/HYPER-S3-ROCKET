# Getting Started with HYPER S3 ROCKET

## What comes installed

| Version | Firmware as shipped |
| :--- | :--- |
| CHARGE, DATA, MODULE | MicroPython, ready to use |
| LOGGER | Flight logging and 3D replay. Updates come from the [STEM FORGE Firmware Hub](https://stemforge-firmware-hub-ptal.fly.dev/) |

**Storage mode:** every board ships with the battery rail switched off. When running from a battery, your code must set **GPIO 21 high** to switch the rail on. From USB-C the board runs either way.

## Option 1: MicroPython with Thonny (CHARGE, DATA, MODULE)

1. Connect the board to your computer with a data-capable USB-C cable.
2. Install **Thonny** from [thonny.org](https://thonny.org).
3. In Thonny, open **Tools > Options > Interpreter**.
4. Choose **MicroPython (ESP32)**, select the board's port, and click **OK**.
5. Open [`Hello World.py`](../../Firmware/Examples/MicroPython/Hello%20World.py), paste it into Thonny and click **Run (F5)**.
6. The blue LED blinks and the greeting appears in the shell.

More scripts are in the [MicroPython examples](../../Firmware/Examples/MicroPython).

To switch on the battery rail in MicroPython:

```python
from machine import Pin
battery_rail = Pin(21, Pin.OUT, value=1)  # HIGH switches the battery rail on
```

## Option 2: Arduino IDE

> Uploading an Arduino sketch replaces the board's firmware: MicroPython on CHARGE, DATA and MODULE, or the flight logging firmware on the LOGGER. You can re-flash MicroPython later.

1. Install the [Arduino IDE](https://www.arduino.cc/en/software).
2. In **File > Preferences**, add this to **Additional Boards Manager URLs**:
   ```text
   https://espressif.github.io/arduino-esp32/package_esp32_index.json
   ```
3. In **Boards Manager**, install **esp32** by Espressif Systems.
4. Follow the [Arduino setup guide](Arduino%20Getting%20Started%20Guide.md) for the board settings and your first upload.

## Option 3: PlatformIO or ESP-IDF in VS Code

1. Install [Visual Studio Code](https://code.visualstudio.com/) and the **PlatformIO IDE** or **Espressif ESP-IDF** extension.
2. Create a project for the **ESP32-S3-DevKitC-1** (`esp32-s3-devkitc-1`).
3. Set up `platformio.ini` for this board:
   ```ini
   [env:esp32-s3-devkitc-1]
   platform = espressif32
   board = esp32-s3-devkitc-1
   framework = arduino            ; or espidf
   board_upload.flash_size = 8MB
   board_build.partitions = default_8MB.csv
   build_flags =
       -D ARDUINO_USB_CDC_ON_BOOT=1
   ```
4. Build and upload over the native USB port.

## If the board doesn't appear

Hold **BOOT**, tap **RESET**, then release **BOOT**. The board starts in its bootloader and its port appears. Upload again, then tap **RESET** to run your code.

## Useful pins

| Pin | Use |
| :--- | :--- |
| GPIO 0 | BOOT button |
| GPIO 21 | Battery rail on (high) or off (low) |
| GPIO 17 / 18 | Internal I²C SCL / SDA |
| GPIO 1 / 2 | External I²C SDA / SCL |
| GPIO 26 | Front red LED (lights when low), shared with the charger interrupt |
| GPIO 45 / 48 | Front green / blue LED |
| GPIO 46 | Rear red LED (DATA, LOGGER) |

See the [Hardware Architecture & Specifications](../HYPER-S3-ROCKET-Hardware-Architecture-Specifications.md) for everything else.
