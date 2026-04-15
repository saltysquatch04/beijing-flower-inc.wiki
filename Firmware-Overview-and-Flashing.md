## Flashing

### Prerequisites

- [Arduino IDE](https://www.arduino.cc/en/software)
- ESP32 board package installed
- Python and `esptool` installed (`pip install esptool`)
- Required libraries:
  - `esp_camera`
  - `ESP32_OV5640_AF`
  - `ArduinoJson`
  - `WiFiClientSecure`

### Configuration Before Flashing

Before uploading, several files need to be updated with your network, server, and
location details.

**`camera_init.cpp` — Location coordinates (weather-adaptive exposure):**

The camera uses your coordinates to fetch cloud cover data from the weather API, which
determines the auto-exposure level. Update the defines at the top of the file:

```cpp
#define ROCHESTER_LAT 43.1566   // Replace with your latitude
#define ROCHESTER_LNG -77.6088  // Replace with your longitude
```

To find your coordinates, use [Google Maps](https://maps.google.com) — right-click your
location and the coordinates will appear at the top of the context menu.

**`sleep_logic.cpp` — Location coordinates (sunrise/sunset scheduling):**

The sleep scheduler also uses coordinates to fetch accurate sunrise and sunset times for
your location. Update the same lat/lng values in this file:

```cpp
#define LOCATION_LAT 43.1566   // Replace with your latitude
#define LOCATION_LNG -77.6088  // Replace with your longitude
```

> **Note:** Both `camera_init.cpp` and `sleep_logic.cpp` require coordinates — make
> sure to update both files. Using mismatched or default coordinates will cause
> incorrect exposure settings and wrong sleep/wake times for your location.

**`wifi_init.cpp` — Wi-Fi credentials:**

```cpp
const char* ssid = "YOUR_NETWORK_NAME";
const char* password = "YOUR_NETWORK_PASSWORD"; // Add this line if your network requires a password
```

If your network requires a password, add the `password` variable and pass it into
`WiFi.begin()`:

```cpp
WiFi.begin(ssid, password); // Only add the password variable if necessary
```

**Main `.ino` file — Webhook details:**

```cpp
const char* webhookHost = "your.server.address";
const int   webhookPort = 443;
const char* webhookPath = "/your/webhook/path";
```

Replace these values with the host, port, and path of your n8n webhook endpoint.

### Board Settings

| Setting | Value |
|---|---|
| Board | XIAO_ESP32S3 |
| PSRAM | OPI PSRAM (**must be enabled**) |
| Upload Speed | 921600 |

### Flashing Updated Firmware

When uploading new firmware to a device that has already been flashed, the ESP32-S3
must first be manually put into bootloader mode and its flash erased before a new
upload will succeed.

#### Step 1 — Enter Bootloader Mode

1. Connect the XIAO ESP32-S3 to your computer via USB-C
2. Hold the **BOOT** button on the board
3. While holding BOOT, press and release the **RESET** button once
4. Release the **BOOT** button — the device is now in bootloader mode

#### Step 2 — Erase Flash

With the device in bootloader mode, run the following command, replacing `YOUR_COM_PORT`
with the correct port (e.g. `COM3` on Windows or `/dev/ttyUSB0` on Linux/macOS):

```bash
python -m esptool --chip esp32s3 --port YOUR_COM_PORT erase-flash
```

> **Prerequisites:** Python and `esptool` must be installed before running this command.
> Install esptool with: `pip install esptool`

#### Step 3 — Upload Firmware

Once the flash is erased, upload the firmware from Arduino IDE as normal:

1. Select the correct board and port in Arduino IDE
2. Ensure PSRAM is enabled in **Tools → PSRAM → OPI PSRAM**
3. Click **Upload**

### First-Time Flashing Steps

1. Connect the XIAO ESP32-S3 to your computer via USB-C
2. Select the correct board and port in Arduino IDE
3. Ensure PSRAM is enabled in **Tools → PSRAM → OPI PSRAM**
4. Update coordinates in `camera_init.cpp` and `sleep_logic.cpp`
5. Update Wi-Fi credentials in `wifi_init.cpp`
6. Update webhook details in the main `.ino` file
7. Click **Upload**