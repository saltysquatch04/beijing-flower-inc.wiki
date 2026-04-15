**
# Daily & Weekly Summary Workflow
## Introduction
They are the system’s secondary workflows. They run on schedules and summarize daily and weekly analyses based on the data stored in the database. They are mainly used for record recapping and trend monitoring.
  
## Daily Summary Workflow
![daily summary flow](images/daily_summary_flow.png) 
  
## Weekly Summary Workflow
![weekly summary flow](images/weekly_summary_flow.png) 
  
## High-level Execution
  
### Normal Path
  

| Workflow<br> | Trigger (Scheduled)<br> | Steps<br> |
| --- | --- | --- |
| Daily Summary Workflow<br> | Every day at 9 PM<br> | Grab analyses from the day > Combine them > Perform AI analysis > Save daily analysis to the database<br> |
| Weekly Summary Workflow<br> | Every Sunday at 9 PM<br> | Grab analyses from the week > Combine them > Perform AI analysis > Save weekly analysis to the database<br> |

  
## Nodes
  
**Scheduled**: Trigger of the flow that automatically starts every day/Sunday at 9 PM.
**MySQL - Execute a SQL query**: Find analyses that are logged in the ImageAnalysis table during the day.
**Code in JavaScript**: Combine the analyses found into one query to send to the AI agent.
**AI Agent**: Perform AI analysis using the Azure OpenAI gpt-4.1 Chat Model on the query input and generate structured data as output. Results include a summary.
**AI Agent Success**:
*   **MySQL - Insert or update rows in a table**: Log the timestamp (current day) and the summary from the AI agent in the DailySummary/WeeklySummary table.
 