# Camera Configuration

The camera is initialized in `camera_system.cpp` inside the `camera_init()` function.
Most settings are fixed for optimal image quality, but resolution and JPEG quality
can be adjusted if needed.

---

## Resolution

Resolution is set via the `frame_size` field in `camera_config_t`:

```cpp
config.frame_size = FRAMESIZE_UXGA;
```

To change it, replace `FRAMESIZE_UXGA` with any value from the table below:

| Constant | Resolution |
|---|---|
| `FRAMESIZE_QQVGA` | 160 × 120 |
| `FRAMESIZE_QVGA` | 320 × 240 |
| `FRAMESIZE_VGA` | 640 × 480 |
| `FRAMESIZE_SVGA` | 800 × 600 |
| `FRAMESIZE_XGA` | 1024 × 768 |
| `FRAMESIZE_HD` | 1280 × 720 |
| `FRAMESIZE_SXGA` | 1280 × 1024 |
| `FRAMESIZE_UXGA` | 1600 × 1200 (recommended) |
| `FRAMESIZE_QXGA` | 2048 × 1536 |
| `FRAMESIZE_QSXGA` | 2592 × 1944 (OV5640 max) |

`FRAMESIZE_UXGA` is recommended. While the OV5640 supports up to 2592×1944, going above
UXGA risks memory allocation failures due to the ESP32-S3's limited PSRAM. If a higher
resolution is required, ensure sufficient heap is available and test thoroughly before
deploying.

---

## JPEG Quality

JPEG quality is set via the `jpeg_quality` field in `camera_config_t`:

```cpp
config.jpeg_quality = 4;
```

This value ranges from **0** (highest quality, largest file) to **63** (lowest quality,
smallest file).

> **A value of `4` is recommended.** Going below this drastically increases frame buffer size, risking memory allocation failures in PSRAM, and provides no meaningful quality improvement for LLM analysis.

---

## Weather-Adaptive Settings

The camera automatically adjusts exposure, gain, brightness, and saturation based on
current weather conditions fetched from the Open-Meteo API. This does not need to be
manually configured. See the comments in `camera_init()` for the specific values used
under each `LightCondition` mode (`LIGHT_NORMAL`, `LIGHT_DARK`).