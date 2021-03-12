## Metadata_Start
## title: G-Suite
## original-url : https://docs.dnif.it/v91/docs/g-suite-connector
## Metadata_End
G-Suite connector uses the pull method to fetch logs from Google G-Suite Report API

## Prerequisites

We need to enable report api from the following link and save the file credentials.json​. Reference: [https://developers.google.com/admin-sdk/reports/v1/quickstart/python](https://developers.google.com/admin-sdk/reports/v1/quickstart/python){target="_blank"}

## Enable Reports API

* Click Enable the **Reports API** button to create a new Cloud Platform project and automatically enable the Reports API.
* Provide the **New Project** name and click NEXT.
* Configure your OAuth client select the **appropriate option** and click **CREATE**.
* Click **DOWNLOAD CLIENT CONFIGURATION** to get the credentials and then click DONE.
* You will get the **credentials.json** which will be used to configure the **DNIF G-Suite Connector**.

## Integration of G-Suite Connector with DNIF

* Login to DNIF Console using valid credentials.
* Hover on the **Administration** icon on the left sidebar of the Home screen, from the option displayed select **Manage Components**, the following screen will be displayed. 

![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28759%29.png){height="" width=""}

Click the Component name against the Adapter component, health page will be displayed, the connectors list is displayed at the bottom of the page.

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
* The following are the configurations to forward G-Suite Connector logs to DNIF.‌

|Field Name|Description|
|---|---|
|Connector Name|Enter a name for the connector|
|Connector Type|Enter G-Suite connector|
|Log Types|Select the log types provided by google like admin, login, calendar, chat, meet, etc.|
|Credentials File |Enter the details from credentials.json file, which is downloaded while configuring the reports API|
