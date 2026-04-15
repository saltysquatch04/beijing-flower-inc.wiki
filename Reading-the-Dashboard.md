### The Dashboard

![dashboard-screenshot](images/dashboard.jpg)

---

#### Calendar Selection

![calendar-widget](images/calendar.png)

The user can navigate the calendar widget to make a specific selection to view the flowers at that time.

* **Date Selection:** At the top of the widget, the user can navigate through previous and current months.
* **Availability:** Each day of the month is available to select as long as that day has already passed.
* **Visual Indicators:**
    * The **selected day** will be highlighted in **magenta**.
    * The **current day (today)** will have a light border and can be hovered to indicate it is today.
* **Time Selection:** At the bottom of the widget, the time is segmented into 10-minute intervals. The user can move forward and backward through the hours of the day to choose the exact time. Times that have not yet passed on the current day are not selectable.

---

#### Selected Flower Widget

![selected-flower-widget](images/selected_flower_widget.png)

This widget presents data based on the current calendar selection.

The top row shows the **Hydration Status**, **Hydration Level**, and **AI Certainty**. The AI Certainty value indicates the confidence level of our AI’s system in the analysis it made based on the selected flower image.

**Hydration Level Statuses**

The Hydration Status aligns with the Hydration Level accordingly. The ideal Hydration Level is **4**, which indicates the healthiest state. The following icons show what each Hydration Level represents:




| ![Healthy](images/healthy_status.png) | ![Mild](images/mild_status.png) | ![Moderate](images/moderate_status.png) | ![Severe](images/severe_status.png) |
| :---: | :---: | :---: | :---: |
| **4: Healthy** | **3: Mild** | **2: Moderate** | **1: Severe** |
| (4 Green Bars) | (3 Yellow Bars) | (2 Orange Bars) | (1 Red Bar) |

![flower-photo-preview](images/flower_preview.png)

This is the preview version for seeing the photo for that selected time, as well as the AI analysis associated with it.

---

#### Daily Summary and Weather Widget

The Overall Daily Summary widget can be expanded into its full description by clicking the **See More** button.

<table>
<tr>
<td>

**Daily Summary**
![daily-summary-widget](images/daily_summary_widget.png)

</td>
<td>

**Weather**
![weather-widget](images/weather_widget.png)

The Weather widget displays the user’s location and temperature, as well as the current weather conditions.

</td>
</tr>
</table>

**Expanded Summary View**

![expanded-summary-modal](images/expanded_summary.png)

When clicking the magenta **See More** button, a modal pops up with the full text and larger image to view.

---

#### Weekly Data Chart

![weekly-data-chart](images/weekly_data.png)

* **Y-Axis:** Represents four levels: Healthy, Mild, Moderate, and Severe. The values for each day are the sum average of the hydration score.
* **X-Axis:** Shows each day of the week, starting with Sunday and ending with Saturday.

---

#### Weekly Summary

![weekly-summary-widget](images/weekly_summary_widget.png)

This widget presents a weekly summary provided by our AI system which has created an overall summary based on the scores for all of the days of the selected week.