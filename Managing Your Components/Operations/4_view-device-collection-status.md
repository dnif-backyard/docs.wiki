## Metadata_Start
## title: Device Collection Status
## original-url : https://docs.dnif.it/v91/docs/view-device-collection-status
## Metadata_End
DNIF library has extractors ready to ingest data from all types of devices. It auto detects devices sending logs to DNIF and the extractors associated with them, this information is listed on the device management screen. It lists the devices that are sending logs to the console along with the IP addresses, extractors and streams associated for informational purposes. In addition, A provision has been made to manually add devices when it is required for the rare case where one needs to make a specific parser mapping for a particular device.

:::(Info)
* Extractors are used to extract information from the incoming logs.
* Streams are the logical partitions into which different log types are distributed.
:::

## How to view Device Collection Status?

* Click **Streams** icon on the left navigation bar of the Home Screen and then click on **Collection Status**, to view all the devices sending logs to console.

![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28892%29.png){height="" width=""}

The Collection Status screen displays the following details:

|Field Name|Description|
|---|---|
|Source|Displays the IP Address/ name of the Connector sending logs to console|
|Extractors|Display the extractors mapped to the device|
|Stream|Displays the stream category of the logs|
|Status|Displays the status of the device, active/inactive|
|Edit|You can override the auto detected extractors by manually adding an extractor from the drop down. The overridden extractors can also be rolled back to its original auto detected value. Refer below **How to manually override and rollback an extractor?**|

* Click **Refresh** icon on the right corner above the list to refresh the list. On successful update the following message will be displayed on screen.

**Device List Fetched Successfully**

## How to manually override and rollback an extractor?

### To manually override an extractor:

![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28892%29.png){height="" width=""}

* Click the **Edit** icon against the required device. The extractor column of the device will be changed into edit mode.

![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28893%29.png){height="" width=""}

* Select the radio button to manually override the selected extractor. 

![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28894%29.png){height="" width=""}

* Select the required extractor from the dropdown and click Save. The Device will be updated with the new extractor as shown below

![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28895%29.png){height="" width=""}

:::(Info)
This **Blue** icon in the above screen indicates that the extractor has been overridden 
:::

### To rollback an overridden extractor 

![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28892%29.png){height="" width=""}

* Click the edit icon against the overridden device.

![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28896%29.png){height="" width=""}

* Select the radio button, to rollback the extractor to the original auto detected value. The following screen is displayed

![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28897%29.png){height="" width=""}

* Click **Save**. The Device will rollback to its original autodetected value as shown below

![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28892%29.png){height="" width=""}
