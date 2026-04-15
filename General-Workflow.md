# Introduction
This is the system’s primary workflow. It is triggered when the camera delivers the captured image, stores the relevant data, runs the analysis process, and notifies users when dehydration occurs.

![image.png](/.attachments/image-a659fdba-573b-4d90-9997-bc9c6d88dce1.png)
  
## High-level execution
  
### Normal Paths
  

| Path<br> | Trigger (If statement)<br> | Steps<br> |
| --- | --- | --- |
| Healthy flowers<br> | The AI thinks the flowers in the image are healthy<br> | Receive image > Save it to disk > Perform AI analysis > Healthy flower > Save image information to the database > Save AI analysis information to the database > End<br> |
| Unhealthy flowers<br> | The AI thinks the flowers in the image are mildly, moderately, or severely dehydrated<br> | ↳ Find users who are subscribed and have not been notified 24 hours ago, or more > Send dehydration notification to them > Save it to the database > End<br> |

  
### Error Paths
  

| Path<br> | Trigger (If statement)<br> | Steps<br> |
| --- | --- | --- |
| AI agent error<br> | The AI calling process fails and does not return a value<br> | Perform AI analysis > AI agent error >  Check if last notification of this type was sent 24 hours ago, or more > Send error notification to admins > Save it to the database<br> |
| Invalid image<br> | The AI thinks there are no visible flowers and soil details in the image <br> | Perform AI analysis > Invalid image >  Check if last notification of this type was sent 24 hours ago, or more > Send error notification to admins > Save it to the database<br> |
| Email error<br> | The email sending process fails and does not deliver the notification<br> | Send dehydration notification > Email error >  Check if last notification of this type was sent 24 hours ago, or more > Send error notification to admins > Save it to the database<br> |
| Low battery (runs under an independent branch of the workflow that will not interrupt other actions)<br> | The monitoring system’s battery is lower than a certain amount (3.2)<br> | Receive image > Low battery >  Check if last notification of this type was sent 24 hours ago, or more > Send error notification to admins > Save it to the database<br> |

  
## Nodes
  
**Image webhook (Webhook)**: Trigger of the flow that responds when the camera delivers the captured image, and returns the image in a base64 string, its capture time (timestamp), and the battery level of the camera.
*   **Save it to disk (Read/Write Files from Disk)**: Combine the timestamp field with .jpg, and save the image to disk.
    
*   **Perform AI analysis (AI Agent)**: Perform AI analysis using the Azure OpenAI gpt-4.1 Chat Model on the image input and generate structured data as output. Results include is_flower, flower_species, hydration_status, hydration_status_confidence_score, analysis, and recommendation.
    
*   **AI Agent Success**:
    
    *   **If**: Check if the AI thinks the image contains visible flower and soil details based on the result of the is_flower field.
        
    *   **If true (valid image)**:
        
        *   **MySQL - Insert or update rows in a table**: Log the file name from the trigger, file path from the disk, and flower species, hydration status, and hydration status confidence score from the AI agent in the Picture table.
            
        *   **MySQL - Insert or update rows in a table**: Log the file name from the trigger, analysis, and recommendation from the AI agent in the Image Analysis table.
            
        *   **If**: Check if the AI thinks the flowers are unhealthy based on the result of the hydration_status field.
            
        *  !!! **If true (unhealthy flowers)**:
            
            *   **MySQL - Execute a SQL query**: Find users in the Users table who are opted in to receive notifications and have not received notifications in the past 24 hours. If dehydration occurs, the issue will not be resolved quickly. However, the workflow will be triggered every 10 minutes, and the camera location is fixed. In this case, to prevent users from receiving many repetitive emails, the team set the notification schedule to every 24 hours.
                

*   **If**: Check whether more than 0 users meet the condition.
    
*   **If true**:
    
    *   **Send Email**: Send the dehydration notification to users using the configured Gmail account.
        
    *   **Send Email Success**:
        
        *   **Code in JavaScript**: Collect the emails of users who received the notification and combine them into a list.
            
        *   **MySQL - Insert or update rows in a table**: Log the send time, recipients’ email addresses, and the notification type (Hydration) in the Notification table. !!!
            
    *   **Send Email Error (email error)**:
        
        *   **MySQL - Execute a SQL query**: Find the last System-Email type notification in the Notification table.
            
        *   **If**: Check if the email error notification was sent 24 hours ago based on the timestamp field.
            
        *   **If true**:
            
        *   **Send Email**: Send the email error notification to admins using the configured Gmail account. 
            
        *   **MySQL - Insert or update rows in a table**: Log the send time, admins’ email addresses, and the notification type (System-Email) in the Notification table.
            

*   **If false (invalid image)**:
    
    *   **MySQL - Execute a SQL query**: Find the last System-Camera type notification in the Notification table.
        
    *   **If**: Check if the invalid image notification was sent 24 hours ago based on the timestamp field.
        
    *   **If true**:
        
        *   **Send Email**: Send the invalid image notification to admins using the configured Gmail account. 
            
        *   **MySQL - Insert or update rows in a table**: Log the send time, admins’ email addresses, and the notification type (System-Camera) in the Notification table.
            
        *   **AI Agent Error**:
            
        *   **MySQL - Execute a SQL query**: Find the last System-Agent type notification in the Notification table.
            
        *   **If**: Check if the agent error notification was sent 24 hours ago based on the timestamp field.
            
        *   **If true**:
            
            *   **Send Email**: Send the agent error notification to admins using the configured Gmail account. 
                
            *   **MySQL - Insert or update rows in a table**: Log the send time, admins’ email addresses, and the notification type (System-Agent) in the Notification table.
                
            *   **If**: Check if the battery level is lower than 3.2 based on the battery field.
                
            *   **If true**:
                
                *   **MySQL - Execute a SQL query**: Find the last System-Battery type notification in the Notification table.
                    
                *   **If**: Check if the low battery notification was sent 24 hours ago based on the timestamp field.
                    
                *   **If true**:
                    
                    *   **Send Email**: Send the low battery notification to admins using the configured Gmail account. 
                        
                    *   **MySQL - Insert or update rows in a table**: Log the send time, admins’ email addresses, and the notification type (System-Battery) in the Notification table.
