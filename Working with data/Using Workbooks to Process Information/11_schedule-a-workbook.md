## Metadata_Start
## title: Schedule a Workbook
## original-url : https://docs.dnif.it/v91/docs/schedule-a-workbook
## Metadata_End
A Workbook with a collection of queries can be saved and scheduled to run at set intervals. Users don’t have to manually write a query every time, the scheduler will run the query at the designated time and signal the users in case of any threat detection. It provides control and visibility into the enterprise.

:::(Info)
All the workbooks scheduled will be executed based on Local timezone
:::

## How to schedule a workbook?

* Hover on the **Workbooks** icon on the left navigation bar, it will display the folder wise view of existing workbooks in the cluster.

![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28550%29.png){height="" width=""}

* Click the **plus** icon at the top right corner of the Workbooks list page to create a new workbook, the following screen is displayed.

![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28552%29.png){height="" width=""}

* Click the **plus** icon on the Workbook page and then add a DQL /Search / Code / AI Block.

![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28555%29.png){height="" width=""}

* Enter the required query and click **Run**, to view the query result.

![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28556%29.png){height="" width=""}

* Once you have added all the required blocks in the Workbook. Click **Save**, to save your Workbook.
* The **Schedule** icon is displayed, once you save the Workbook.

![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28625%29.png){height="" width=""}

* Click **Schedule** icon on the top right corner of the screen to schedule a Workbook

![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28623%29.png){height="" width=""}

Workbooks can be either be:

* Scheduled
* Streamed

:::(Info)
* Select **Off** to disable any scheduled / streamed jobs.
* The **Schedule** icon is displayed only on the saved Workbook.
:::

The following parameters are available for Scheduled jobs:

|Time Range|Description|
|---|---|
|Run Daily|Schedule on a daily basis at a particular time|
|Run Weekly|Schedule on a weekly basis at a particular time. You can schedule it for multiple days in a week.|
|Run Monthly|Schedule on a monthly basis at a particular date and time|
|Run Cron (Custom)|Enter the required Cron Value to be scheduled. The cron value should be entered in <Minute-Hour-Date of Month-Month-Day of Week> format. <ul>For example, 21 4 1 2 1 <li>21 represents minutes<li>4 represents hours<li>1 represents date of the month<li>2 represents month<li>1 represents day of the week<ul><li>Here in the above example, the scheduler will run at 4:21 on 1st February, 2021 (Monday|
|Timezone|Select the timezone as per your local time zone.|

* Click **OK**, to schedule a Workbook and then click **Save** to update the details.

For more examples refer the following table:
|Minute|Hour|Date of the Month|Month|Day of the Week|Result|
|---|---|---|---|---|---|
|21|4|* |2|* |The scheduler will run at 4:21 on 1st February, 2021 (Monday)|
|21|4|* |2|3|The scheduler will at 4:21 on 3rd February, 2021 (Wednesday|

:::(Info)
* If the value is left as . * * * * * then the cron will be scheduled to run after every minute.
* If the fields for date, year, and day are mentioned as * then it will be scheduled for that set time everyday.
* If the fields for month and day of the week are mentioned as *, then the cron will be scheduled for the particular date and time every month.
* If only the day of the week is mentioned as *, the cron will be scheduled for the particular date of the month.
* Example: 00 01 * 10 * . If the time is set to 1:00 on October and the fields of date and day of the week are marked as *. In this case it will be scheduled to run at 1:00 am. on 1st of October 2020.
:::

* For more details on Workbooks refer [Create a Workbook](/v91/docs/using-workbooks-to-process-information){target="_blank"}.
