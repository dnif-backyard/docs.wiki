## Metadata_Start
## title: Beats
## original-url : https://docs.dnif.it/v91/docs/connectors
## Metadata_End
Beats are open source data shippers that you install as agents on your servers to send operational data to the DNIF Beats Connector. DNIF supports collecting from all available OSS beats but recommends integration with Winlogbeat for Windows and Auditbeat for Linux systems.

## Integration of Beats Connector with DNIF

* Login to DNIF Console using valid credentials.
* Hover on the **Administration** icon on the left sidebar of the Home screen, from the option displayed select **Manage Components**, the following screen will be displayed. 

![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28759%29.png){height="" width=""}

Click the **Component name** against the **Adapter** component, health page will be displayed, the connectors list is displayed at the bottom of the page.

![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28760%29.png){height="" width=""}

:::(Info)
By default, **Syslog Connector** and **PICO** connector will be automatically added while onboarding Adapter.
:::

* Connectors can be managed using the following icons displayed on each row of the connector.

|Icon|Description|
|---|---|
|![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28761%29.png){height="" width=""}|Indicates that the connector is up and running|
|![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28762%29.png){height="" width=""}|Indicates that the particular connector is stopped|
|![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28763%29.png){height="" width=""}| Click this to restart the connector|

## How to add Connectors?

This section helps you to add connectors such as TLS, AWS, or RDBMS based on your requirement.

* Click the **plus** icon in yellow  to add new connectors, Select the required connector, enter the connector configurations and save the details.
* The following are the configurations to forward Beats Connector logs to DNIF.‌

### Configuration
#### Beats

Beats are open source data shippers that you install as agents on your servers to send operational data to the DNIF Beats Connector. It provides Beats for capturing:

* Linux Audit Logs - Auditbeat
* Filebeat
* Metricbeat
* Windows event logs - Winlogbeat

The following are the configurations to forward Beats Connector logs to DNIF.‌
![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28490%29.png){height="" width=""}

|Field |Description|
|---|---|
|Connector Name|Enter a name for the connector|
|Connector Type|Enter Beats Connector|
|Host Port|Port at which you want to configure the connector|
|Beats User|Enter a Username. **Note:** This username will be used during the installation process (Winlogbeat and Auditbeat).|
|Beats Password|The password is auto generated.**Note:** This password will be used during the installation process (Winlogbeat and Auditbeat)|

:::(Info)

* The Username and Password generated while configuring the connector needs to be added while configuring the following product of beats.
* Each Beat is a separately installable product.
:::

#### Auditbeat 

* Auditbeat is a lightweight shipper that can be installed on the server to audit the users and process activities of the system.
* It collects and centralizes audit events from the Linux Audit Framework.
* It is used to detect changes to critical files, like binaries and configuration files, and identify potential security policy violations.

#### Installation

* Download the OSS version of the auditbeat from the following link: [https://www.elastic.co/downloads/beats/auditbeat-oss](https://www.elastic.co/downloads/beats/auditbeat-oss){target="_blank"} 

* After installation locate and edit the **auditbeat.yml** file from the **/etc/auditbeat/auditbeat.yml** path		

* Locate the Outputs session in the file and then locate Elasticsearch Output in it.
![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28491%29.png){height="" width=""}

```
output.elasticsearch:

# Array of hosts to connect to.
    	hosts: ["https://<ip_address>:<port>"]

  # Protocol - either `http` (default) or `https`.
  #protocol: "https"
    	ssl.enable: true
    	ssl.verification_mode: none
  # Authentication credentials - either API key or username/password.
  #api_key: "id:api_key"
    	username: ""
    	password: ""

```
|Field|Description|
|---|---|
|ip_address|Enter IP address of the adapter where Beats Connector is configured.|
|Port |Enter the same port number that was provided while configuring the Beats Connector.|
|Username|Enter the same username that was provided while configuring the Beats Connector.|
|Password|Enter the same password number that was provided while configuring the Beats Connector.|

Auditbeat includes a service unit for Linux systems with **systemd.** Users can manage Auditbeat by using the following **systemd** commands.

* Enter the following command to start Auditbeat

```
systemctl start auditbeat 
```

* Enter the following command to Stop Auditbeat

```
systemctl stop auditbeat 
```

* Enter the following command to view status of  Auditbeat

```
systemctl status auditbeat
```
:::(Info)
By default, the Auditbeat service starts automatically when the system boots
:::

* To enable auto start use the following command:

```
systemctl enable  auditbeat
```

* To disable auto start use the following command:

```
systemctl disable auditbeat
```

### Filebeat

Filebeat is a lightweight shipper for forwarding and centralizing log data.
Installed as an agent on your servers, Filebeat monitors the log files or locations that you specify, collects log events, and forwards them to the Beats Connector

#### Installation
	

* Download the OSS version of the filebeat from the following link: [https://www.elastic.co/downloads/beats/filebeat-oss](https://www.elastic.co/downloads/beats/filebeat-oss){target="_blank"}
* Ater installation locate and edit the filebeat.yml file from the **/etc/filebeat/filebeat.yml** path
* Locate the Outputs session in the file and then locate **Elasticsearch Output** in it.

![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28774%29.png){height="" width=""}

```
output.elasticsearch:
  # Array of hosts to connect to.
    	hosts: ["https://<ip_address>:<port>"]
  #hosts: ["localhost:9200"]

  # Protocol - either `http` (default) or `https`.
  #protocol: "https"
   	ssl.enable: true
   	ssl.verification_mode: none

  # Authentication credentials - either API key or username/password.
  #api_key: "id:api_key"
   	username: ""
   	password: ""
```

~~And also locate Filebeat inputs and comment the enabled: false line.~~

![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28775%29.png){height="" width=""}

```
filebeat.inputs:

# Each - is an input. Most options can be set at the input level, so
# you can use different inputs for various configurations.
# Below are the input specific configurations.

- type: log

# Change to true to enable this input configuration.
#enabled: false
```

|Field|Description|
|---|---|
|Ip_address|Enter IP address of the adapter where Beats Connector is configured.|
|Port|Enter the same port number that was provided while configuring the Beats Connector.|
|Username|Enter the same username that was provided while configuring the Beats Connector.|
|Password|Enter the same password number that was provided while configuring the Beats Connector.|

Filebeat includes a service unit for Linux systems with systemd. Users can manage Filetbeat by using the following systemd commands.

* Enter the following command to Start Filebeat:

```
systemctl start Filebeat 
```

* Enter the following command to Stop Filebeat:

```
systemctl stop Filebeat 
```

* Enter the following command to view the Status of Filebeat:

```
systemctl status Filebeat 
```

:::(Info)
By default, the Auditbeat service starts automatically when the system boots. 
:::
	

* To enable auto start use the following command:

```
systemctl enable Filebeat 
```

* To disable auto start use the following command:

```
systemctl disable Filebeat 
```

### Metricbeat

Metricbeat is a lightweight shipper that you can install on your servers to periodically collect metrics from the operating system and from services running on the server.
Metricbeat takes the metrics and statistics that it collects and ships them to the output that you specify, such as Beats Connector

#### Installation

* Download the OSS version of the metricbeat from the following  link: [https://www.elastic.co/downloads/beats/metricbeat-oss](https://www.elastic.co/downloads/beats/metricbeat-oss){target="_blank"}
* After installation locate and edit the metricbeat.yml file from the /etc/metricbeat/metricbeat.yml path
* Locate the Outputs session in the file and then locate Elasticsearch Output in it.

![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28776%29.png){height="" width=""}

```
output.elasticsearch:
  # Array of hosts to connect to.
    	hosts: ["https://<ip_address>:<port>"]

  #Protocol - either `http` (default) or `https`.
  #protocol: "https"
    	ssl.enable: true
    	ssl.verification_mode: none
  # Authentication credentials - either API key or username/password.
  #api_key: "id:api_key"
    	username: ""
    	password: ""
```

|Field|Description|
|---|---|
|Ip_address|Enter IP address of the adapter where Beats Connector is configured.|
|Port|Enter the same port number that was provided while configuring the Beats Connector.|
|Username|Enter the same username that was provided while configuring the Beats Connector.|
|Password|Enter the same password number that was provided while configuring the Beats Connector.|

Metricbeat includes a service unit for Linux systems with systemd. Users can manage Metricbeat by using the following systemd commands.

* Enter the following command to start metricbeatt:

```
systemctl start metricbeat
```

* Enter the following command to stop metricbeatt:

```
systemctl stop metricbeat
```

* Enter the following command to view status of metricbeatt:

```
systemctl status metricbeat 
```

:::(Info)
By default, the Auditbeat service starts automatically when the system boots. 
:::

* To enable or disable auto start use the following command:

```
systemctl enable  metricbeat 
```

* To disable auto start use the following command:

```
systemctl disable metricbeat 
```

### Winlogbeat

* Winlogbeat ships Windows event logs to Beats Connector. You can install it as a Windows service.
* Winlogbeat reads from one or more event logs using Windows APIs, filters the events based on user-configured criteria, then sends the event data to the configured outputs (Beats Connector).
* Winlogbeat watches the event logs so that new event data is sent in a timely manner.
* The read position for each event log is persisted to disk to allow Winlogbeat to resume after restarts.
* Winlogbeat can capture event data from any event logs running on your system. (like application events, hardware events, security events, system events)	

#### Installation

* Download the Winlogbeat zip file from the following link [https://www.elastic.co/downloads/beats/winlogbeat-oss](https://www.elastic.co/downloads/beats/winlogbeat-oss){target="_blank"} 
* Extract the contents into C:\Program Files. 
* Rename the winlogbeat-<version> directory to Winlogbeat. 
* Open a PowerShell prompt as an Administrator (right-click on the PowerShell icon and select Run As Administrator). 
* From the PowerShell prompt, run the following commands to install the service.
![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28492%29.png){height="" width=""}
	
```
output.elasticsearch: 

 # Array of hosts to connect to.
    	hosts: ["https://<ip_address>:<port>"]

  #Protocol - either `http` (default) or `https`.
  #protocol: "https"
    	ssl.enable: true
    	ssl.verification_mode: none
  # Authentication credentials - either API key or username/password.
  #api_key: "id:api_key"
    	username: ""
    	password: ""
```

|Field|Description|
|---|---|
|ip_address|Enter IP address of the adapter where Beats Connector is configured.|
|Port|Enter the same port number that was provided while configuring the Beats Connector.|
|Username|Enter the same username that was provided while configuring the Beats Connector.|
|Password|Enter the same password number that was provided while configuring the Beats Connector.|

* After you save your configuration file, test it with the following command.

```
.\winlogbeat.exe test config -c .\winlogbeat.yml -e
```

* Winlogbeat comes with predefined assets for parsing, indexing, and visualizing your data. 

* To load these assets from the installation directory, execute the following command

```
.\winlogbeat.exe setup -e
```

* To start the Winlogbeat service, execute the following


```
C:\Program Files\Winlogbeat> Start-Service winlogbeat
```
			

* You can view the status of the service and control it from the Services management console in Windows. 

* To launch the management console, run this command:

```
C:\Program Files\Winlogbeat> services.msc
```

* To stop the Winlogbeat service execute the following command:

```
C:\Program Files\Winlogbeat> Stop-Service winlogbeat
```

