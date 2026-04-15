Have tables that would relate to each other through foreign keys, this would be part of the login/authentication method where we would save password hashes for the user to log into the database so they can access it. The Picture table would have the general information of the picture/image files and the Image Analysis table would have the AI analysis for each corresponding image. The email notification verification table would contain the timestamp and photo analysis for tracking purposes if a front end visualization for tracking and logging the emails was to be implemented.
    

## Tables

*   Pictures

*   Image Analysis
    
*   Users
    
*   Notification
    
*   Daily Summary
    
*   Weekly Summary
    
  
![er diagram](images/er_diagram.png) 

## Data Dictionary

| Field Name<br> | Data Type<br> | Field Length<br> | Constraint<br> | Description<br> |
| --- | --- | --- | --- | --- |

## Picture

| FileName<br> | Varchar <br> | 255<br> | PK, FK (Image Analysis), NN<br> | Name of image files<br> |
| --- | --- | --- | --- | --- |
| FilePath<br> | Varchar <br> | 512<br> | NN<br> | Path of the image files<br> |
| HydrationStatus<br> | Varchar<br> | 45<br> | NN<br> | Hydration status of the flowers<br> |
| HydrationStatusConfidenceScore<br> | Varchar<br> | 10<br> | NN<br> | The hydration status of the flowers’ confidence score<br> |
| FlowerSpecies<br> | Varchar<br> | 45<br> | NN<br> | Species of flower<br> |

## Image Analysis

| FileName<br> | Varchar <br> | 255<br> | PK, NN<br> | Name of image files<br> |
| --- | --- | --- | --- | --- |
| Analysis<br> | Longtext<br> | Very long<br> | NN<br> | Analysis of the image from the AI model<br> |
| Recommendation<br> | MediumText<br> | Long<br> | NN<br> | Recommendation response from the AI model<br> |

## Users

| Email<br> | Varchar<br> | 255<br> | PK, NN<br> | Email of users<br> |
| --- | --- | --- | --- | --- |
| Username<br> | Varchar<br> | 16<br> | NN, UNIQUE<br> | Username for user login<br> |
| Passwd<br> | Varchar<br> | 32<br> | NN<br> | Hashed password for user login<br> |
| Notification<br> | Tinyint<br> | 1<br> | NN<br> | User decides if they want to receive the notification<br> |

## Notification

| Timestamp<br> | Varchar<br> | 255<br> | PK, NN<br> | The timestamp of when the image was taken/the email was sent<br> |
| --- | --- | --- | --- | --- |
| Email<br> | Varchar<br> | 255<br> | NN<br> | Email of the user who received the notification<br> |
| Type<br> | Varchar<br> | 16<br> | PK, NN<br> | The type of the notification being sent to the user (hydration: end users, system: system administrators)<br> |

## Daily Summary

| Date<br> | Date<br> | YYYY-MM-DD<br> | PK<br> | The date of the summary<br> |
| --- | --- | --- | --- | --- |
| Analysis<br> | MediumText<br> | 16MB<br> | NN<br> | Summary analysis from the AI for the day.<br> |

## Weekly Summary

| Date<br> | Date<br> | YYYY-MM-DD<br> | PK<br> | The date of the week of analysis<br> |
| --- | --- | --- | --- | --- |
| Analysis<br> | MediumText<br> | 16MB<br> | NN<br> | Analysis summary of the week<br> |