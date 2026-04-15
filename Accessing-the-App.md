### The Dashboard

![dashboard-screenshot](images/dashboard.jpg)

---

#### Calendar Selection

![calendar-widget](/.attachments/==image_0==-3c742d3a-453f-454e-ae79-7e9985a179ac.png)

The user can navigate the calendar widget to make a specific selection to view the flowers at that time.

* **Date Selection:** At the top of the widget, the user can navigate through previous and current months.
* **Availability:** Each day of the month is available to select as long as that day has already passed.
* **Visual Indicators:**
    * The **selected day** will be highlighted in **magenta**.
    * The **current day (today)** will have a light border and can be hovered to indicate it is today.
* **Time Selection:** At the bottom of the widget, the time is segmented into 10-minute intervals. The user can move forward and backward through the hours of the day to choose the exact time. Times that have not yet passed on the current day are not selectable.

---

#### Selected Flower Widget

![selected-flower-widget](/.attachments/==image_0==-3c632f90-5a71-4848-bd89-cb2222fc41ff.png)

This widget presents data based on the current calendar selection.

The top row shows the **Hydration Status**, **Hydration Level**, and **AI Certainty**. The AI Certainty value indicates the confidence level of our AI’s system in the analysis it made based on the selected flower image.

**Hydration Level Statuses**

The Hydration Status aligns with the Hydration Level accordingly. The ideal Hydration Level is **4**, which indicates the healthiest state. The following icons show what each Hydration Level represents:




| ![==image_0==.png](/.attachments/==image_0==-41a28aa3-add9-432e-b7c4-2955c46c0eb7.png) | ![Mild](/.attachments/==image_0==-253ecd0f-3184-459c-8596-f934d8ba824c.png) | ![Moderate](/.attachments/==image_0==-48dba54e-b0a3-42dd-a88d-1dc1146f06d1.png) | ![Severe](/.attachments/==image_0==-f1a31a1f-2076-4e56-a148-0aac15d03e05.png) |
| :---: | :---: | :---: | :---: |
| **4: Healthy** | **3: Mild** | **2: Moderate** | **1: Severe** |
| (4 Green Bars) | (3 Yellow Bars) | (2 Orange Bars) | (1 Red Bar) |

![flower-photo-preview](/.attachments/==image_0==-95c31ea8-1cb4-4b91-9fbb-0bc03f14f879.png)

This is the preview version for seeing the photo for that selected time, as well as the AI analysis associated with it.

---

#### Daily Summary and Weather Widget

The Overall Daily Summary widget can be expanded into its full description by clicking the **See More** button.

<table>
<tr>
<td>

**Daily Summary**
![daily-summary-widget](/.attachments/==image_0==-6d91f9e7-1fe8-4074-abc4-f89e67906322.png)

</td>
<td>

**Weather**
![weather-widget](/.attachments/==image_0==-2eb17e36-c2ed-461a-90eb-5ae325966bf2.png)

The Weather widget displays the user’s location and temperature, as well as the current weather conditions.

</td>
</tr>
</table>

**Expanded Summary View**

![expanded-summary-modal](/.attachments/==image_0==-7adb2bf5-c642-4eb6-b7dc-abd8bb6e3133.png)

When clicking the magenta **See More** button, a modal pops up with the full text and larger image to view.

---

#### Weekly Data Chart

![weekly-data-chart](/.attachments/image-0a14779c-79b1-4451-b3a1-2639e5f8e4e3.png)

* **Y-Axis:** Represents four levels: Healthy, Mild, Moderate, and Severe. The values for each day are the sum average of the hydration score.
* **X-Axis:** Shows each day of the week, starting with Sunday and ending with Saturday.

---

#### Weekly Summary

![weekly-summary-widget](/.attachments/image-090370f4-a371-4932-9da9-b07f90104c41.png)

This widget presents a weekly summary provided by our AI system which has created an overall summary based on the scores for all of the days of the selected week.