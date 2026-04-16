# Restarting Services

## Restarting the ESP32
      
The ESP32 restarts itself automatically after each deep sleep cycle. If the device appears stuck or unresponsive:
- Press the physical RESET button on the XIAO ESP32-S3 board, or unplug and replug the USB-C power cable
- The device will re-run setup(), reconnect to WiFi, and resume normal operation

To reflash firmware, connect via USB and upload from Arduino IDE. Ensure the correct board (XIAO ESP32-S3) and PSRAM setting (OPI PSRAM) are selected in Tools.

## Restarting Apache2
SSH into the host VM and run:

```bash
sudo systemctl restart apache2
```

To check the current status:
```bash
sudo systemctl status apache2
```

If Apache2 fails to restart, check the error log for the cause:
```bash
sudo tail -f /var/log/apache2/error.log
```

## Restarting MySQL
SSH into the host VM and run:

```bash
sudo systemctl restart mysql
```

To check the current status:
```bash
sudo systemctl status mysql
```

> **Note:** Restarting MySQL will briefly interrupt all active database connections.
> Normal operation resumes automatically once the service is back online.

## Re-activating n8n Workflows
- Go to your n8n instance's web dashboard
- Open the relevant workflow
- Toggle the Active switch off, wait 5 seconds, then toggle it back on
- Confirm the webhook node displays the Production URL

