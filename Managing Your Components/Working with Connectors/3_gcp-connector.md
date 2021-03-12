## Metadata_Start
## title: GCP
## original-url : https://docs.dnif.it/v91/docs/gcp-connector
## Metadata_End
GCP (Google Cloud Platform) connector pulls the GCP activity logs from Google Cloud

## Prerequisites

* Create a key to access the GCP APIs [https://cloud.google.com/iam/docs/creating-managing-service-account-keys#iam-service-account-keys-create-console](https://cloud.google.com/iam/docs/creating-managing-service-account-keys#iam-service-account-keys-create-console){target="_blank"}.
* Enable data access logs if not activated [https://cloud.google.com/logging/docs/audit/configure-data-access](https://cloud.google.com/logging/docs/audit/configure-data-access){target="_blank"}


## Integration of AWS Connector with DNIF

* Login to DNIF Console using valid credentials.
* Hover on the **Administration** icon on the left sidebar of the Home screen, from the option displayed select **Manage Components**, the following screen will be displayed. 

![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28759%29.png){height="" width=""}

* Click the **Component name** against the **Adapter** component, health page will be displayed, the connectors list is displayed at the bottom of the page.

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

* Click the plus icon in yellow to add new connectors, Select the required connector, enter the connector configurations and save the details.
* The following are the configurations to forward GCP Connector logs to DNIF.‌

|Field Name|Description|
|---|---|
|Connector Name|Enter a name for the connector|
|Connector Type|Enter GCP connector|
|Credentials File |Enter the details from credentials.json file, which is downloaded while configuring the reports API|
|Resource|Enter the Project Name for which the logs will be fetched|
