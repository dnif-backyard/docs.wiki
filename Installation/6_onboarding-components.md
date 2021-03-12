## Metadata_Start
## title: Onboarding Components
## original-url : https://docs.dnif.it/v91/docs/onboarding-components
## Metadata_End
Onboarding is the initial process of adding components to the DNIF platform. Once we start the components using docker-compose file, it will be listed under the Components section for onboarding. Core is the only component that would be displayed as active, rest of the components will be listed as inactive. This document describes the steps and procedures to activate the onboarded component.

* Hover on the **Administration** icon on the left navigation panel of the Home screen, from the option displayed select **Manage Components**, the following screen will be displayed. 

![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28497%29.png){height="" width=""}

* Click the refresh icon to view the list of onboarded components. Core is the only component that would be auto configured by itself and will display the status as **Active**. All the other components will be in **Inactive** state and should be activated manually.

## How to activate and onboard a Datanode?

* Click the **Inactive** status of the datanode, Activate Datanode pop up screen is displayed.

![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28707%29.png){height="" width=""}

|Field|Description|
|---|---|
|Name |Enter a name for the selected component|
|Local IP |Indicates the Local IP of the datanode, this field is auto populated|
|Host name|Indicates the hostname of the Datanode, this field is auto populated|
|Submit|Click **Submit**, the status of the component will change to Processing and on completion of onboarding process, the component status is displayed as **Active**|

* The Datanode component has been successfully activated and onboarded.

## How to activate and onboard an Adapter?

* Click the **Inactive** status of the Adapter, the Activate Adapter pop up screen is displayed.
* It displays the following fields

![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28500%29.png){height="" width=""}

|Field |Description|
|---|---|
|Name|Enter a name for the Adapter|
|Local IP|Indicates the Local IP of the Adapter, this field is auto populated|
|Host name|Indicates the hostname of the Adapter, this field is auto populated|
|Scope|Enter the scope name to which the Adapter is assigned to.|
|Submit|Click **Submit**, the status of the component will change to Processing and on completion of onboarding process, the component status is displayed as **Active**|

The Adapter component has been successfully activated and onboarded. 

:::(Info)

* A deployment is ready only when all the components i.e. Core, Datanode Master, Adapter and at least one datanode - are in active state. 
* Although the deployment of Core and Datanode Master are done through a single instance, it will be displayed separately here.

![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28709%29.png){height="" width=""}
:::
