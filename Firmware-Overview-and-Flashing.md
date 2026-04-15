The firmware runs on the XIAO ESP32-S3 Sense and is responsible for capturing photos,
uploading them to the backend, and managing deep sleep scheduling. It is written in C++
using the Arduino framework.

***

## Source Files

| File | Responsibility |
|---|---|
| `camera_init.cpp` | Camera hardware initialization, sensor settings, autofocus, weather-adaptive exposure |
| `photo_capture_and_send.cpp` | Frame capture and chunked HTTPS multipart POST to n8n webhook |
| `sleep_logic.cpp` | Deep sleep scheduling based on sunrise/sunset and 10-minute capture intervals |
| `time_utils.cpp` | NTP time sync and timestamp formatting |
| `wifi_init.cpp` | Wi-Fi connection |
| `logger.cpp` | Serial and in-memory log buffer; SD card log saving |
| `camera_system.h` | Shared function declarations and the global `logBuffer` |

***

## Startup Sequence

On each wake from deep sleep, the firmware runs `setup()` once and `loop()` once before
entering deep sleep again. The execution order is:

**`setup()`**
1. Connect to Wi-Fi (`initWiFi()`)
2. Initialize and configure the camera — including fetching weather data for
   exposure adjustment (`camera_init()`)

**`loop()`**

3. Sync time via NTP and get current timestamp (`initTime()`, `getTimeStruct()`, `formatTimestamp()`)
4. Capture photo and POST to n8n webhook (`capturePhotoAndSendData()`)
5. Calculate sleep duration based on sunrise/sunset (`setSleepSchedule()`)
6. Mount SD card and save log file (`saveToSDCard()`)
7. Clear log buffer (`clearLog()`)
8. Configure timer wakeup and enter deep sleep (`esp_deep_sleep_start()`)

***

## Sleep Scheduling

The firmware uses the [Sunrise-Sunset API](https://sunrise-sunset.org/api) to fetch
daily sunrise and sunset times for the device's location. During daytime, it sleeps
until the next 10-minute clock boundary (e.g., waking at :00, :10, :20...). At night,
it sleeps until the following sunrise. If the API is unavailable, it falls back to a
hardcoded window of 08:00–17:00.

***

## Image Upload

Photos are sent to the n8n webhook as a multipart/form-data HTTPS POST request
containing the JPEG image and a timestamp field. The image is transmitted in 512-byte
chunks with up to 3 retries per chunk. The firmware waits up to 15 seconds for a server
response before closing the connection.

***

## Logging

All log messages are written to the Serial monitor and accumulated in a global
`logBuffer` string defined in `logger.cpp`. After each capture cycle, the log is saved
to the SD card as a `.txt` file named after the current timestamp, then cleared before
deep sleep.

***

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

> [!NOTE]
> Both `camera_init.cpp` and `sleep_logic.cpp` require coordinates — make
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

> [!NOTE]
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