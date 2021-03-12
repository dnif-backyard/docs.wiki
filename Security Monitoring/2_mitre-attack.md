## Metadata_Start
## title: MITRE ATT&CK
## original-url : https://docs.dnif.it/v91/docs/mitre-attack
## Metadata_End
The MITRE ATT&CK Framework helps DNIF in their efforts to understand attacker behaviour and mitigate the risks and threats facing them using Workbooks, Connected Signals and other threat detection mechanisms. With DNIF the threat detection, investigation and response procedure is automated. You can directly map the observations in the environment to the techniques and tactics.

## MITRE ATT&CK Framework and DNIF

With DNIF’s built-in pattern detection, anomaly detection, outlier detection, and predictive analytics, you will have a real-time visibility across thousands of data streams and seamlessly detect and predict conditions that indicate potential performance, reliability or security issues. 

Security teams can associate the different alerts generated with specific tactics and techniques within the MITRE ATT&CK framework. As time advances more and more tactics, techniques, malicious actors, tools, malware and mitigations are identified during operations and added to the MITRE ATT&CK knowledge base. This helps in management and tracking of defensive measures and strengthening the overall security of the organization. By utilizing this data security teams can track alerts and gather insight with a clearer understanding of the different attack vectors used against your organization. 

## Benefits

* **Real-time visibility:** With continuous monitoring and real-time visibility, threats can be detected on a real-time basis, way before the damage is done, a timely response can be  beneficial in terms of both resource utilization and reputation.
* **Context:** For true security effectiveness, threat alerts must contain context to allow security teams to effectively prioritize threats and organize response.
* **Data awareness:** Data awareness helps you to identify the threats that are capable of causing harm to the enterprise data, its sensitivity, value, and other factors that contribute to the formulation of an appropriate response.

## How to monitor MITRE ATT&CK?

MITRE ATT&CK monitoring displays all the various techniques that fall under each tactic. The list of all the workbooks with adversaries under each technique are displayed, indicating the techniques an attacker may have taken. You can easily visualize the security breaches within the organization and ways to mitigate them.

* Click the **MITRE ATT&CK** icon on the left navigation panel of the DNIF console.

![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28848%29.png){height="" width=""}

* The green bar next to the technique indicates that there are workbooks with active signals and blue bar indicates that there are no active signals. 

* It displays the count of all the workbooks with adversaries under each technique. The list of active workbooks are highlighted in blue and the grey field indicates the total number of workbooks. 

:::(Info) 
* You can toggle between **Show active** link on the right corner of the screen to view only active workbooks.
* The **Search** icon will help you to search for any specific techniques.
:::

![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28849%29.png){height="" width=""}

* Click the count block to view the workbooks, it will list down the workbook names.

![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28850%29.png){height="" width=""}

* Click the workbook that you want to investigate. It will help you to trace the attack points through the signals raised.

:::(Info)
The workbook will open in edit mode / view mode as per the role assigned.
:::

## Streams

* On the Mitre Att&ck page, streams option is displayed on the top right corner of the screen. 

![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28848%29.png){height="" width=""}

* Click streams option on the right side of the top bar, a panel will be displayed as follows: 

![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28851%29.png){height="" width=""}

The panel displays the all the streams available in the workbook, each stream displays the following details:


|Indication|Description|
|---|---|
|Green vertical bar|This indicates that there are active incoming signals for this stream|
|Blue vertical bar|This indicates that there are no active signals but logs are available for this stream.|
|Light Grey vertical bar|This indicates there are no active workbooks but logs are available for this stream|
|Dark grey vertical bar|This indicates there are no active signals and logs are also not available for this stream.|
|![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28800%29.png){height="" width=""}|Displays the log size of the particular stream|
|![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28795%29.png){height="" width=""}|Displays the number of workbook associated with this particular stream|
|![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28796%29.png){height="" width=""}|Displays the number of tactics involved|
|![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28797%29.png){height="" width=""}|Displays the number of techniques used|
|![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28852%29.png){height="" width=""}|Displays the number of active signals|
|![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28853%29.png){height="" width=""}|Displays the timeline graph for that particular stream related to signals|

* Click the stream and it will automatically highlight all the workbooks that has the selected stream under each tactic

![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28854%29.png){height="" width=""}

* The green bar next to the technique indicates that there are workbooks with active signals and blue bar indicates that there are no active signals. 


