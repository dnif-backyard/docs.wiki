## Metadata_Start
## title: Working with Services
## original-url : https://docs.dnif.it/v91/docs/working-with-services-1
## Metadata_End
This section helps you to manage and monitor the services of Adapter.

## How to view Adapter Services?

* Hover on the **Administration** icon on the left sidebar of the Home screen, from the option displayed select **Manage Components**, the following screen will be displayed. 

![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28917%29.png){height="" width=""}

* Click the **Component name** to view the Health page of that particular Component.

![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28548%29.png){height="" width=""}

* Services can be managed using the **Manage** icon displayed on the top right corner of the Adapter Health screen.

:::(Info) (Note)
You can edit the name of the component on the top left corner of the screen using the **Edit**  icon and then click **Save**, to save the component name.
:::

|Icon|Description|
|---|---|
|![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28710%29.png){height="" width=""}| Click this icon to list the services of the Adapter component. Each service listed can be started / stopped / restarted.|
|![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28711%29.png){height="" width=""}| Indicates that the services is up and running|
|![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28712%29.png){height="" width=""}|Indicates that the particular service is stopped|
|![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28713%29.png){height="" width=""}| Click this to restart the service|

The Adapter services can be individually started / stopped / restarted from the following screen

![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28920%29.png){height="" width=""}

The AD component displays the following services:

|Field Name|Description|
|---|---|
|Event Processor| Event Processor allows ingestion of logs from connectors, the logs are then extracted and enriched.<li>**Log Level:** Used to know the status of the logs updated before forwarding to the next queue.The logging level can be set with below integer values: <ul><ul><li>DEBUG<li>INFO<li>WARNING<li>ERROR<li>CRITICAL</ul></ul><li>**Geo Enrichment:** Used to enable/disable geo-enrichment for parsed as desired (PAD) log events.|
|Indexer Process|<li>**Log Level:** Used to control the logging level for Indexer. Used to know the status of the logs updated before forwarding to the next queue.The logging level can be set with below integer values: <ul><ul><li>DEBUG<li>INFO<li>WARNING<li>ERROR<li>CRITICAL</ul></ul><li>**Stream Catching Size:** The maximum size for which the events will be collected before writing to Datanode. By default, the value is 10000.<li>**User:** The user name used to access the setup<li>**Active Time Windows:** Used to define the active time windows to collect logs before writing it to Datanode. For example, if Active Time Windows is configured to 5 minutes, the 5 minutes window (current plus last 4 minutes window) will be available to collect logs.|
|Adapter Pipeline|<li>**No. of Pipelines:** Used to spawn parallel pipelines to consume, extract, enrich, and store the various raw logs published into the queue by different connectors, eventually helping us to achieve a higher EPS.| 
