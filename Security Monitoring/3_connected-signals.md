## Metadata_Start
## title: Connected Signals
## original-url : https://docs.dnif.it/v91/docs/connected-signals
## Metadata_End
In any environment, during the process of collecting, processing and analyzing data, outliers can come from many sources and hide in many dimensions. Detecting outliers is of major importance for the success and survival of organizations.The rule based correlation, on-demand outlier detection and anomaly models along with automated analysis through graph analytics and threat intelligence ensures to lighten the load on Analysts by adding contexts to everything that demands attention. You can have a detailed understanding of every signal raised and at the same place, visualize and diagnose all the connected anomalies and compromises that happened, a summary of all the observations are generated. 

## How to detect an Outlier?

* Click the **Signals** icon on the left navigation bar of the Home screen, the following screen will be displayed.

![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28887%29.png){height="" width=""}

* The **Threat Signals** screen displays all the signals that were raised from the workbook. You can click on refresh to update the page, with real- time correlation you will know what is happening. 

The **Threat Signals** screen displays the following:

|Field|Description|
|---|---|
|New Signals|Lists the total count of signals raised during the selected duration|
|Unique suspects|Lists the total count of  unique suspects during the selected duration|
|Unique targets|Lists the total count of  unique targets during the selected duration|
|Unique detections|Lists the total count of unique detections during the selected duration|
|Duration|It will allow you to select a time range based on your requirement.<ol><li> **Quick Select:** In this category you can enter any number and set to retrieve the data for that many minutes/hours or days.</li> <li> **Presets**: Lists all the available preset options.<li>**Date Range**: Select a custom date and time range from the calender.</li>The following are list of available options under Quick Select and Preset. <ul><li>**Last 5 minutes:**  Displays the signals raised during the last 5 minutes <li>**Last 30 minute:** Displays the signals raised during the last thirty minutes<li> **Last one hour:** Displays the signals raised during the last one hour.<li> **Last one day (default value):** Displays the signals raised during last one day. <li>**Last one week:** Displays the signals raised during the last week<li>**Last one month:** Displays the signals raised during the last one month.|
|View Graph|Displays the graphical view for the signals raised.|

The Threat Signals screen displays the details of each signal raised in grid.

![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28889%29.png){height="" width=""}

|Field|Description|
|---|---|
|Signal|Displays the name of the signal, date and time when the signal was raised, tactic and the technique used in the anomaly.|
|Target/Suspect|Displays the target/ suspect of the anomaly raised|
|Source Stream|Displays the Source Stream from where the anomaly was detected|
|Workbook|Displays the Workbook name from where the signal was raised|
|Confidence|Displays the confidence level i.e. the certainty of the raised signal|

* You can click on the workbook to find out what caused it to execute this signal. 

![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28696%29.png){height="" width=""}

* Check the time travel, you will understand when this signal was executed. **For Example:** If a signal was executed in the last five minutes, It will allow you to go back and investigate what happened in the last five minutes that triggered the signal. So you can actually see the list of events that caused the signal to rise.

![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28691%29.png){height="" width=""}

* You can click on **View Graph** to find the connections automatically, it will display all the targets and suspects responsible and affected in the graph.This would save a lot of time for the Analysts, from now on they can easily identify all the anomalies in the network. 

![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28877%29.png){height="" width=""}

* The above screen displays the list of signals detected along with the summary of all the signals raised for the selected duration. You can click on a particular signal to view its details.

![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28878%29.png){height="" width=""}

* Here it displays the signals and artifacts that are part of the graph, multiple systems have been suspected of targeting the system. Click the **Artifacts** tab to view the list of suspects associated with the signals.

The panel displays the following details of the signals raised:

|Indication|Description|
|---|---|
|![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28879%29.png){height="" width=""}|Indicates the number of active signals|
|![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28880%29.png){height="" width=""}|Indicates the number of target users|
| ![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28881%29.png){height="" width=""}|Indicates the number of suspect users.|
|![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28882%29.png){height="" width=""}|Indicates the number of attack tactics used|
|![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28884%29.png){height="" width=""}|Indicates the number of attack techniques used|



