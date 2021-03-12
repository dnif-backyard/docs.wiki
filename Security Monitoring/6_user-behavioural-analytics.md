## Metadata_Start
## title: User behavioral Analytics
## original-url : https://docs.dnif.it/v91/docs/user-behavioural-analytics
## Metadata_End
User Behavior Analytics allows you to identify all the risky users within the network and take appropriate action whenever there is an anomaly. Each and every behaviour deviation is identified and prioritized as per the level of deviation caused. UBA precisely identifies any suspicious activities by tracking user behaviour and raises an alert on every instance of a violation. The streamlined monitoring and detection eases the load on analysts by directing the investigation path and providing accurate visibility of the anomaly. 

## How does behaviour analytics work?

UBA monitors the behavior of users and entities of an organization. It processes this information and decides whether a particular activity or behavior could result in a cyberattack. It will identify what could be a threat and what is normal using a variety of analytics approaches including statistical models, and machine learning rules. A signal is raised for each anomaly detected, based on the severity and confidence level, analysts can easily identify and prioritize genuine threats and respond quickly before these potential threats become breaches.

## Identify Insider threats

Insider threats can come from any insider within an organization with authorized access to your systems, network and applications. Attackers might also target an unsuspecting insider using privilege escalation, an intrusive method to compromise their system and gain access from outside. With correlation rules and statistical analysis, data from across your entire network is collected to perform behavioral analysis and detect anomalies, alerts analysts about security incidents identified. 

## Track Unauthorized Data Access & Exfiltration
On accessing any kind of sensitive data an alert is triggered so that security analysts can track down and analyse if there was a security breach and protect the data from infiltrations. You can easily identify all these acts that can sabotage the organization, keep abreast of these attackers and quickly implement counter measures to block access. 

## Behavioral Profiling and Anomaly detection

Behavioral patterns of users and devices are analysed to create baselines of normal and expected behavior. All new events are compared against these baselines and any deviation from the expected behavior is considered as an anomaly. A signal will be raised to alert the security team on detecting an anomaly so that an appropriate action can be taken. In addition, it provides visual points through graphs so that analysts can proactively investigate any connected anomalous behavior.

## How to analyse User Behavior? 

Click UBA on the left navigation bar of the DNIF Console, It displays the list of risky users and the suspicious activities detected.

![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28847%29.png){height="" width=""}

The activity displayed is based on the timeline. i.e.  5days ago, 6 days ago along with the severity score assigned. The Severity levels can be critical, high, medium or low and are indicated using color codes.

|Color Code|Indication  |
|---|---|
|Red|Critical|
|Orange|High|
|Grey|Low|
|Blue|Medium|
|White| No error|

The UBA screen helps you to visualize the following observations:

Risky Users: Displays the list of all the risky users against whom anomalies were detected and signals were raised. In addition, it also displays the risk score for a particular user assigned on the basis of signals raised from workbook, ML models, outlier detection.

The colours for Risk Score represents the following:

* Red represents that the anomaly is high at risk.
* Orange represents that the anomaly may be less critical
* Green represents the anomaly is least at risk.
* Number in the color code indicates the detection score.
* Displays the signal name, tactic and technique used
* Displays the username of target and suspect.


Click on the Risky User, to view a detailed behavioural information associated with the User

It displays the timeline risk history as follows:

|Field Name| Description|
|---|---|
|Username| Displays the name of the user at risk|
|Method|Displays the tactic and technique that was used for attack. The tactic and technique used will be different for different attacks.|
|Detection Name|Displays the Model Name which has detected an outlier|
|Risk Score|Displays the risk score for that particular user assigned on the basis of signals raised from workbook, ML models, outlier detection.|
|Last Seen|Displays when the last anomaly by this user was detected.|

:::(Info) ()
Baseline charts for the machine learning models associated with a particular user will also be displayed.e
:::



