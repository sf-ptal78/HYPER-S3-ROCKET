# Step-by-step Thonny setup guide for backers

# 🛸 Getting Started with HYPER S3 ROCKET

Welcome to the STEMFORGE™ HYPER S3 ROCKET flight computer (development board) ecosystem! Whether you are a beginner or a veteran aerospace engineer, we have tailored an onboarding experience just for you.

---

## 🎉 What Comes Pre-Installed
* **CHARGE, DATA and MODULE** come **pre-flashed with MicroPython firmware**.
* **LOGGER** comes with flight logging and 3D replay firmware, not MicroPython. Firmware updates are installed from the [STEMFORGE Firmware Hub](https://stemforge-firmware-hub-ptal.fly.dev/). The MicroPython and Arduino code will be hosted there too.

On CHARGE, DATA and MODULE there is no software toolchain to install or firmware to upload before you start coding. Just plug in, and your board is ready.

### 🐍 Option 1: The Quick-Start MicroPython Experience (CHARGE, DATA and MODULE)
This is the fastest path to reading telemetry data and testing your flight systems using **Thonny IDE**.

1. Connect the HYPER S3 ROCKET to your computer using a data-capable **USB-C cable**.
2. Download and install **Thonny IDE** from [thonny.org](https://thonny.org).
3. Open Thonny, click on **Tools** > **Options** > **Interpreter**.
4. Select **MicroPython (ESP32)** from the dropdown list, select your board's active COM/Serial Port, and click **OK**.
5. Copy the code from [**`Hello World.py`**](../../Firmware/Examples/MicroPython/Hello%20World.py), paste it into Thonny, and click the green **Run (F5)** button.
6. Watch the blue LED blink and check the terminal for the greeting. More scripts are in the [MicroPython examples folder](../../Firmware/Examples/MicroPython).

---

## 🛠️ Advanced Options: C++ Compilers & Professional IDEs
If your rocketry project demands maximum execution speed, high-frequency flight loops, or low-level memory control, the HYPER S3 ROCKET dual-core ESP32-S3 chip fully supports industry-standard C++ workflows.

*⚠️ Note: Flashing a C++ program replaces the firmware on the board: MicroPython on CHARGE, DATA and MODULE, or the flight logging firmware on LOGGER. To return to MicroPython later, you will need to re-flash the MicroPython `.bin` file.*

*💡 Tip: If your computer does not see the board's serial port when you upload, hold the **BOOT** button while plugging in the USB-C cable to enter the bootloader, then release it and try again.*

### 🥈 Option 2: The Arduino IDE Compiler
Great for makers who want access to a massive ecosystem of ready-made C++ sensor libraries.
1. Download and install the latest **Arduino IDE** from [arduino.cc](https://arduino.cc).
2. Go to **File** > **Preferences** and add the following URL to your **Additional Boards Manager URLs**:
   ```text
   https://espressif.github.io/arduino-esp32/package_esp32_index.json
   ```
3. Open the **Boards Manager**, search for **esp32** by Espressif Systems, and hit install.
4. Select **Tools** > **Board** > **ESP32S3 Dev Module** and apply these core hardware settings:
   * **USB CDC On Boot:** Enabled *(Crucial for keeping your Serial Monitor connection active)*
   * **PSRAM:** Disabled *(this board's ESP32-S3-MINI-1-N8 module has no PSRAM)*
   * **Flash Size:** 8MB (64Mb)
5. For a step-by-step list of board settings and upload steps, see our [Arduino Getting Started Guide](Arduino%20Getting%20Started%20Guide.md).

### 🥇 Option 3: Professional ESP-IDF or PlatformIO in VS Code
Designed for aerospace developers who want a production-grade, commercial development pipeline.
1. Download and install **Visual Studio Code (VS Code)**.
2. Head to the Extensions marketplace sidebar, search for **PlatformIO IDE** (or the official **Espressif ESP-IDF Extension**), and click install.
3. Create a new project selecting the `ESP32S3 Dev Module` (`esp32-s3-devkitc-1`) as your target profile.
4. Configure your local `platformio.ini` environment file to match the physical board architecture:
   ```ini
   [env:esp32-s3-devkitc-1]
   platform = espressif32
   board = esp32-s3-devkitc-1
   framework = arduino ; Or espidf depending on your preference
   board_upload.flash_size = 8MB ; 8 MB flash on this module
   board_build.partitions = default_8MB.csv ; Partition table for 8 MB
   build_flags = 
       -D ARDUINO_USB_CDC_ON_BOOT=1
   ```
5. Use the terminal task keys inside VS Code to build, optimize, and deploy your custom firmware directly over the native USB JTAG hardware layers.
