# Common Failures and Solutions

## Camera Capture Failure
| Item | Detail |
|--|--|
| Log Message | "Capture attempt failed, retrying..." x3 then "Camera capture failed after retries" |
| Likely Cause | PSRAM fragmentation from HTTP API calls made before camera init, or insufficient PSRAM for the frame buffer |
| Solutions | Ensure fetchWeatherData() and setSleepSchedule() are both called and fully return before camera_init() is called. Verify PSRAM is enabled in Arduino board settings. If persistent, reduce jpeg_quality or switch to FRAMESIZE_SVGA temporarily to confirm PSRAM is the issue. |

## Wi-Fi Failure
| Item | Detail |
|--|--|
| Log Message | "Connecting to WiFi ........" with no IP printed |
| Likely Cause | Wrong SSID/password in wifi_init.cpp, device out of range, or RIT network requiring re-authentication |
| Solutions | Verify SSID and password in wifi_init.cpp. Confirm the device is within range. On RIT networks, MAC address registration may be required — register the ESP32 MAC at start.rit.edu.|

## Webhook/Server Connection Failure
| Item | Detail |
|--|--|
| Log Message | "Connection to server failed" or "No response from server (timeout or connection closed)"|
| Likely Cause | n8n container is down, RIT server is unreachable, or the webhook path has changed |
| Solutions | Check that the n8n container is running (restart n8n if needed). Verify the webhook URL in main_sketch.ino matches the active webhook in the n8n workflow. Confirm the n8n workflow is set to Production (not Test) mode. |

## API Call Failure
| Item | Detail |
|--|--|
| Log Message | "Weather API failed, code: X" or "Sunrise API request failed, code: X" |
| Likely Cause | No internet access from the device, or external API is temporarily down |
| Solutions |  Weather defaults to ae_level=0 (neutral), and sunrise defaults to hardcoded 8AM–5PM window. No action required unless failures are persistent. If persistent, check that the RIT network allows outbound HTTPS to api.open-meteo.com and api.sunrise-sunset.org. |

## n8n Workflow Not Triggering
| Item | Detail |
|--|--|
| Likely Cause | Workflow is in Test mode instead of Production, or the container has restarted and lost active webhooks |
| Solutions | In the n8n UI, open the workflow and confirm the webhook node shows "Production URL" not "Test URL". If the container restarted, re-activate the workflow by toggling it off and on using the toggle switch at the top right of the workflow editor. |

## SD Card Not Saving Logs
| Item | Detail |
|--|--|
| Log Message | "SD mount failed - card not supported or not connected" |
| Likely Cause | SD card not inserted, card not FAT32 formatted, or incompatible card |
| Solutions | Reseat the SD card. Ensure it is formatted as FAT32. Use a card 32GB or smaller. Logs are still saved to Serial even when SD fails, so no data is lost. |