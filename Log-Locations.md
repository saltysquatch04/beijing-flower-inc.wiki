## ESP32 Device Logs
The ESP32 writes logs to 2 destinations every wake cycle:

| Destination | Details |
|--|--|
| Serial Monitor | All logs print in real time during execution in Arduino IDE. |
| SD Card | Logs are written to a .txt file named after the capture timestamp (e.g. '2026-04-04_11-00-16.txt'). If the card is not present, a warning is logged to Serial only. |

Log entries include Wi-Fi connection status, NTP sync, cloud cover reading from Open-Meteo API, camera initialization, image capture progress, webhook transmission byte counts, and sleep duration.

## n8n Workflow Logs
Execution logs for every run are accessible in the UI:

- Navigate to your n8n instance's web dashboard
- Open the relevant workflow (e.g. Team Beijing - General Workflow)
- Click "Executions" in the left sidebar to view all past runs, their status, and per-node output

## Apache2 Logs
Apache2 writes two log files for the application, located at their default paths on the host VM:

| Log File | Path | Contents |
|--|--|--|
| Access Log | `/var/log/apache2/access.log` | Every HTTP request made to the server: IP address, timestamp, request method, URL, response code, and bytes served. |
| Error Log | `/var/log/apache2/error.log` | Server errors, PHP errors, and warnings generated during request handling. |

Logs can be viewed in real time using:
```bash
sudo tail -f /var/log/apache2/access.log
sudo tail -f /var/log/apache2/error.log
```

## Database Logs
The database stores structured logs of every system event. The following tables act as audit logs:

| Table | Contents |
|--|--|
| Picture | Every image received: filename, path, hydration status, confidence score, flower species |
| ImageAnalysis | Full AI analysis text and recommendations per image |
| Notification | Record of every email notification sent, with timestamp and type |
| DailySummary | AI-generated daily summaries |
| WeeklySummary | AI-generated weekly summaries |