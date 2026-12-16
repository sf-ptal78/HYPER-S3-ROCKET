# Arduino Setup for HYPER S3 ROCKET

Three steps to your first upload.

## Step 1: Put the board in upload mode

The first upload needs the bootloader. After that, uploads usually work without the buttons.

1. Connect the board with a data-capable USB-C cable.
2. Hold **BOOT**.
3. Tap **RESET**, then release **BOOT**.

## Step 2: Choose the board settings

In the **Tools** menu, set:

| Setting | Value |
| :--- | :--- |
| Board | **ESP32S3 Dev Module** (under esp32) |
| USB CDC On Boot | **Enabled** |
| USB Mode | **Hardware CDC and JTAG** |
| Flash Size | **8MB (64Mb)** |
| Partition Scheme | **8M with spiffs** (or any 8 MB scheme) |
| PSRAM | **Disabled** |
| Port | The port for the ESP32-S3 |

> Examples that make the board appear as a USB drive (`MSD_4bit_SDMMC_Storage`, `Flash_Mass_Storage_Device`) need **USB Mode: USB-OTG (TinyUSB)** instead.

If **ESP32S3 Dev Module** isn't listed, open **Tools > Board > Boards Manager**, search for **esp32** and install the package by Espressif Systems.

## Step 3: Upload and run

1. Click **Upload**.
2. When the console shows `Hard resetting via RTS pin...`, tap **RESET** if the sketch doesn't start by itself.
3. Open the **Serial Monitor** at 115200 baud.

## Tips

- Close the Serial Monitor before uploading if the port is busy.
- On battery power, set **GPIO 21 high** in `setup()` to switch the battery rail on:
  ```cpp
  pinMode(21, OUTPUT);
  digitalWrite(21, HIGH);
  ```
- Sketches that wait for `Serial` only start once the Serial Monitor is open.

Example sketches are in [`Firmware/Examples/Arduino`](../../Firmware/Examples/Arduino).
