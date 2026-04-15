# Hardware Specifications

This page documents the hardware specifications for the Beijing cut flower monitoring system.

## Active Components

| Component | Part | Role |
|---|---|---|
| Microcontroller | Seeed Studio XIAO ESP32-S3 Sense | Capture, process, and transmit images |
| Camera | OV5640 (5MP) | High-resolution flower imaging |

---

## Microcontroller — XIAO ESP32-S3 Sense

| Attribute | Value |
|---|---|
| Chip | ESP32-S3R8 |
| CPU | Xtensa LX7 dual-core 32-bit, up to 240 MHz |
| PSRAM | 8 MB |
| Flash | 8 MB |
| Wireless | 2.4 GHz Wi-Fi, BLE 5.0 |
| Operating Voltage | 3.3 V (5 V via USB-C) |
| Active Current Draw | 419 mA |
| Deep Sleep Current Draw | 3.98 mA |

---

## Camera — OV5640

The OV5640 was upgraded from the default OV2640 to improve image clarity and LLM analysis accuracy.

| Attribute | Value |
|---|---|
| Sensor | 1/4" CMOS |
| Max Resolution | 2592 × 1944 (5 MP) |
| Operating Voltage | 3.3 V |
| Interface | DVP 8-bit, SCCB control via B2B connector |

---
