## Metadata_Start
## title: Notable Events
## original-url : https://docs.dnif.it/v91/docs/notable-events
## Metadata_End
Notable events displays all the details of the device and system monitor errors and alerts that should be notified to the Administrator. It would assist in identifying the conditions in which the alert was raised so that a further investigation can be done in identifying and resolving the issue. 

Following are the list of notable events, these are events that inform you about the failures in your environment along with the duration so that you can take the appropriate measures to resolve it. 

The events can be segregated into the following categories:

* **Connector Monitor:** The events under the category dev monitor indicates that there was some error in log collection.

|Events|Action|
|---|---|
|Device: [IP Address] has stopped reporting|Verify if the concerned device is forwarding logs|
|All devices have stopped reporting on Scope: dnif_[scopename]|<ol><li>Check if the logs are being forwarded to the Adapter<li>Check for network connectivity issues<li>Contact DNIF support if connectivity is present.|

* **System Monitor**: These events indicate that there was some kind of process failure. 

|Events|Action|
|---|---|
|celery_scheduler is FATAL|Export snapshot of the logs belonging to the component and contact DNIF support|
|Disk usage at 80% <ul>**Note:** Alerts will be raised once the disk usage is equal to or above 80%|Increase the size or free up disk space whichever is applicable|
|System unreachable|<ol> <li>Check for network connectivity between reported components and CORE.<li> If network connectivity is present download snapshot for the component/Cluster and send it to DNIF support|
|Datanode is not responding|Contact DNIF support|
|Disk usage at 80%  <ul>**Note:** Alerts will be raised once the disk usage is equal to or above 80%|<ol><li> Increase the disk space provided.<li>Configure retentions for the required streams<li>Contact DNIF support|
|Storage Leader down|<ol><li> Check for network connectivity<li>Contact DNIF support if connectivity is present.|
|Event processor pipeline is down|Start Event Processor pipeline|

* **Alerts**: These events indicate that there was some kind of unusual behaviour

|Events|Action|
|---|---|
|Pipeline trailing incoming EPS|<ol><li> Check for sudden burst in EPS<li>Check if the Adapter is capable to spawn more Pipelines to consume the increase in EPS|
|Email delivery failure, check SMTP configuration|Reconfigure SMTP with proper credentials|
|Retention service failed to clear [number of] buckets|<ol><li>Check for network connectivity<li>Contact DNIF support if connectivity is present.|
|Unable to snapshot logs|<ol><li>Check for network connectivity<li>Contact DNIF support if connectivity is present.|
|Degradation in datanode transfer|<ol><li>Check for network connectivity and bandwidth between AD and DN Master<li>If network connectivity is present, download log snapshot and send it to DNIF support|
|Datanode(s) not available, stopping ingestion|Contact DNIF support with log snapshot.|
|Potential Datanode transfer failure|<ol><li>Check network connectivity.<li>Check datanode services For more informartion, contact DNIF support|
|Connector [name]: Not Configured|Reconfigure the connector. For more information contact DNIF support.|
|EVTMEM has crossed threshold|Contact DNIF support with log snapshot.|

**Warning:** These events indicate that there could be some critical failures

|Events|Action|
|---|---|
|Datanode(s) storage at 80% utilization. Estimated time remaining: [number] hours/minutes. <ul>**Note**: Alerts will be raised once the disk usage is equal to or above 80%|Increase the disk space provided or add a Datanode. For more information contact DNIF support|
|Datanode transfer cache full, ingestion stopped|Increase the disk space provided. For more information contact DNIF support|

**Service Monitor:** These events indicate that there were some Service Failures

|Events|Action|
|---|---|
|Memory store down|Download log snapshot and send it to DNIF support|
 
**License Alert:** These events indicate that there are some License related errors

|Events|Action|
|---|---|
|Unable to connect to UNET|For all license related issues contact DNIF support|


## How to view Notable Events?

* Hover on the **Administration** icon on the left navigation panel of the Home screen, from the option displayed select **Manage Components**, the following screen will be displayed. 

![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28535%29.png){height="" width=""}

* Scroll to the end of the page to view the notable events of the cluster.
* Click the particular component to view the notable events of a particular component. 

![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28542%29.png){height="" width=""}

* The Notable Events screen displays the following fields:

|Field Name|Description|
|---|---|
|Name|Displays the name of the component|
|Event Type|Displays the event type example : system monitor / device monitor|
|Message|Displays the error message|
|Start Time|Displays the start time when the error was found|
|End Time|Displays the end time when the error was found|

:::(Info)
You can filter notable events on the basis of event types such as System Monitor, Connector Monitor, and Alert.
:::

![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28899%29.png){height="" width=""}

:::(Info)
Similarly, the notable events list will be displayed for all other components.
:::
