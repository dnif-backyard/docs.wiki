## Metadata_Start
## title: Getting Data into DNIF
## original-url : https://docs.dnif.it/v91/docs/getting-data-into-dnif
## Metadata_End
Traditionally the process of ingesting data involves understanding of each event source, resources required etc. DNIF eases out this experience by introducing the process of data ingestion without any additional configurations. Once all the components are up and running,  the only configuration that needs to be done is to forward the incoming logs and the logs will be automatically ingested, extracted and enriched. You don't have to do any additional planning, integrations or configurations to maintain data ingestion.

Logs from various sources are collected using connectors and then streamed to the Event Processor pipeline . It can be used to receive events from external devices using different protocol mechanisms. DNIF Connectors are software components that help in reducing the interoperability burden in heterogeneous environments. 

You can collect data using:

* Syslog Connector 
* Windows (Winlogbeat) 
* Linux (Auditbeat)

:::(Info)
* Syslog Connector ~~and PICO connector ~~will be automatically added (no configurations required) while onboarding Adapter.
* All the other connectors should be added and configured as per requirement.
:::

## How to Ingest Data without any Configuration?

Follow the steps below to ingest data into DNIF without any configurations.

* Ensure that all the components are up and running, Refer [Components and Sequence](/v91/docs/components-and-sequence){target="_blank"}  to get the component up and running.
* Ensure that port 514UDP is open and is not occupied by some other services to enable forwarding of log events.
* Log in to the server as the root user.
* Install syslog package, if you haven’t installed it

```
apt-get install rsyslog
```

* Edit rsyslog configuration with vim /etc/rsyslog.d/50-default.conf and paste following line below

```
*.* @DNIF-Adapter-IP:514
```

* Save the syslog configuration file.

* Restart the rsyslog service.

```
/etc/init.d/rsyslog restart
```
After the above steps are performed, the logs are automatically ingested into DNIF.


## How to view Connectors?

* Hover on **Manage** icon on the left navigation panel of the Home screen, from the option displayed select Manage Components, the following screen will be displayed. 

* Click the **Component name** against the Adapter component, the health page will be displayed, the connectors list is displayed at the bottom of the page.

* Connectors can be managed using the following icons displayed on each row of the connector.

|Icon |Description|
|---|---|
|![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28506%29.png){height="" width=""}|Indicates that the connector is up and running|
|![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28508%29.png){height="" width=""}|Indicates that the particular connector is stopped|
| ![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28505%29.png){height="" width=""}|Click this to restart the connector|

## How to configure Connectors?

This section helps you to add connectors such as TLS, AWS, o365, Gsuite or RDBMS based on your requirement.

* Click **plus** icon on the right side of the connectors section to add new connectors, Select the required connector, enter the connector configurations and click **Save** icon to save the details.

### Configuration
#### Beats

Beats are open source data shippers that you install as agents on your servers to send operational data to the DNIF Beats Connector. It provides Beats for capturing:

* Linux Audit Logs - Auditbeat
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

