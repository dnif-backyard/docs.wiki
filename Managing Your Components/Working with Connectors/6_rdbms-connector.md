## Metadata_Start
## title: RDBMS
## original-url : https://docs.dnif.it/v91/docs/rdbms-connector
## Metadata_End
RDBMS connector fetches the logs from one of these SQL databases (MySQL / Oracle / MS SQL / PostgreSQL). This connector can read logs from a single table in a database. The RDBMS connector will backoff for configured time when no logs are fetched from the API.

## Pre-requisites

* Read only database user to access the table records from the python script.
* Port needs to be opened explicitly to access DB
    * MySQL default port: 3306
    * Oracle default port: 1521
    * MS SQL default port: 1433
    * PostgreSQL default port: 543

## Integration of RDBMS Connector with DNIF

* Login to DNIF Console using valid credentials.
* Hover on the **Administration** icon on the left sidebar of the Home screen, from the option displayed select **Manage Components**, the following screen will be displayed. 

![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28759%29.png){height="" width=""}

Click the **Component name** against the **Adapter** component, health page will be displayed, the connectors list is displayed at the bottom of the page.

![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28760%29.png){height="" width=""}

:::(Info)
By default, Syslog Connector and PICO connector will be automatically added while onboarding Adapter.
:::

* Connectors can be managed using the following icons displayed on each row of the connector.

|Icon|Description|
|---|---|
|![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28761%29.png){height="" width=""}|Indicates that the connector is up and running|
|![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28762%29.png){height="" width=""}|Indicates that the particular connector is stopped|
|![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28763%29.png){height="" width=""}| Click this to restart the connector|

## How to add Connectors?

This section helps you to add connectors such as TLS, AWS, or RDBMS based on your requirement.

* Click the **plus** icon in yellow to add new connectors, Select the required connector, enter the connector configurations and save the details.
* The following are the configurations to forward RDBMS Connector logs to DNIF.‌

|Field Name|Description|
|---|---|
|Connector Name|Enter a name for the connector|
|Connector Type|Enter RDBMS connector|
|Host IP| Enter the host IP address where the database is hosted. This will be displayed as the value of DevSrcIP|
|Host Port|Enter the Port number where the database is hosted.|
|Database User|Enter the username of the user accessing the database|
|Database password|Enter the password of the user accessing the database|
|Driver Mode|Enter the mode (odbc or jdbc)|
|Sql Database Type|Select valid sql database type from dropdown|
|Database Name|Enter the name of the database|
|Table Name|Enter  the name of the table|
|Marker Field|Enter the name of the field which is the primary key|
|Marker Value|Enter the value of the field which is mentioned as the primary key in marker_field|
|SQL Query|SQL query for fetching data from a specific table. <ul><li>The {0} and {1} denote the table name and marker_field respectively and should be mentioned in the same manner (as {0} and {1}) for any type of query.<li>The {2} and {3} denote the marker_value and fetch_limit respectively and should be mentioned in the same manner (as {2} and {3}) for any type of query)
