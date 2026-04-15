# System Health Examination Workflow

## Introduction
This is the system’s additional flow of monitoring camera and the General Workflow’s health.
  
![system examination flow](images/health_exam_flow.png) 
  
High-level Execution
  
## Normal Path


| Workflow<br> | Trigger (Scheduled)<br> | Steps<br> |
| --- | --- | --- |
| System Health Examination Workflow<br> | Every 5 minutes, from 8 AM to 5 PM (General Workflow’s scheduled time)<br> | The trigger time is within the active window > Grab the last image that was added to the database > Check if the difference between the timestamp and the current time is less than 11 minutes > Set the reason variable to "System is healthy" > End<br> |

  
## Error Paths
  

| Path<br> | Trigger (If statement)<br> | Steps<br> |
| --- | --- | --- |
| Outside of the active window (ESP 32 sleeping time)<br> | The flow triggered outside of the active window<br> | Grab the sunrise and sunset times > Calculate the active window of the ESP 32 > Compare the trigger time and the active window > The trigger time is within the active window > Set the reason variable to "Outside active window - ESP32 sleeping" > End<br> |
| System Error<br> | No images were added to the database during the past 11 minutes<br> | The trigger time is within the active window > Grab the last image that was added to the database > Check if the difference between the timestamp and the current time is more than 11 minutes > Send an error notification to admins > End<br> |


## Nodes
  
**Scheduled**: Trigger of the flow that automatically starts every 5 minutes, from 6 AM to 9 PM.
**HTTP Request - GET**: Retrieve sunrise and sunset times.
**Code in JavaScript**: Calculate the active hours of the flow.
**If**: Check if the triggered time falls into the active hours.
**If true**:
*   **MySQL - Execute a SQL query**: Find the last image that was added to the Picture table.
*   **If**: Check if the difference between the timestamp and the current time is more than 11 minutes.
*   **If true**:
    *   **Send Email**: Send the system error notification to admins using the configured Gmail account.
*   **If false**: Set the reason variable to "System is healthy".
**If false**:
**Edit Fields (Set)**: Set the reason variable to "Outside active window - ESP32 sleeping".
