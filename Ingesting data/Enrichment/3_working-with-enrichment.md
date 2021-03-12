## Metadata_Start
## title: Working with Enrichment
## original-url : https://docs.dnif.it/v91/docs/working-with-enrichment
## Metadata_End
Most logs by themselves are devoid of internal business context like HR details for a User or asset inventory details for a server and external intelligence like location and threat intel which could add a lot more context to monitored activities. DNIF provides real-time and customizable event data enrichment which reduces overall investigation times.

## How Data Enrichment Works?

Data is enriched at the time of ingestion and enriched fields are stored alongside the raw log and parsed fields in the Datanode. Enrichment data is made available through Enrichment Buckets which are scheduled on a daily basis (midnight). You can view the enriched details only on the next day after the enrichment has been applied.

## How does it help?

Data enrichment in SIEM involves monitoring user behavior to detect anomalies, this approach includes:

* **Contextualize data:** Data Enrichment process adds context to the data, this helps a great deal in identifying what, why and how during investigations and assists security teams to triage alerts faster. Data enrichment plays a key role in weeding out noise and prioritizing high risk threats.
* **Reduced response times:** Faster triage means faster remediation, since incident handlers now have a contextual storyline to help them connect the dots. Events forwarded to your SIEM solution are supplemented with threat intelligence from your chosen intel providers in real time.
* **Leverage actionable threat intelligence:** Tapping into an expansive pool of indicators of compromise (IOCs) from multiple sources helps you learn from others mistakes and detect known threats rapidly, without much manual investigation. Enriched Data is used to validate threats and provide additional insight during incident investigation.

## How to view Enrichments?

* Hover on the **System** icon on the left navigation bar of the Home screen and select **Enrichment**, the following page will be displayed.

![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28644%29.png){height="" width=""}

The above page displays the following details.

|Field|Description|
|---|---|
|Name|Name of the enrichment bucket|
|Field|Fields that would be enriched based on the bucket|
|Author|The email address of the user who created this enrichment bucket|
|Type|The type of enrichment, whether it is a custom / native enrichment. <li>**Custom:** A customised enrichment created as per particular requirement.<li>**Native:** An enrichment in its native format.|
|Status|The bucket is active / inactive|
|Version|Displays the version number of the enrichment bucket.|

## How to define a Custom Enrichment Bucket?

* To create a custom enrichment, click the **plus** icon on the Enrichment list page.

![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28655%29.png){height="" width=""}

* Enter a name for the enrichment bucket you are about to create and you can directly start writing in the yaml editor. 

![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28656%29.png){height="" width=""}

The  yaml format is as follows:
```
bucket: User   
fields:        
  - User
schema-version: 1.0
source:       
  - sourcetype: sql
    query: "SELECT $SuspectUser, SUM($DetectionScore) as $Score, $Occurrences FROM SIGNALS GROUP BY $SuspectUser, $Occurrences HAVING $Score > 5 ORDER BY $Score DESC LIMIT 10;"
    enr_key: '{$SuspectUser}@net-mon.net'    
    enr_values:
      annotate:              
        UserRisk: HIGH
      translate:             
        $Occurrences : Count
        $Score : RiskScore
```

|Field|Description|
|---|---|
|Bucket|Enter the name for the enrichment bucket. The enrichment process will be based on the bucket name.For example: If the bucket name is user, enrichment will be applied to all the user related fields.|
|Fields|Enter the field names to be enriched. Example : If you create a bucket name as user, all the user related fields such as ($user, $target user, $suspect user) will be enriched from this bucket.|
|schema-version|Enter the schema version|
|Source|List of sources for the enrichment bucket. **Note:** There can be multiple sources for one enrichment bucket<li>**Source Type:** Enter the source type i.e. DQL/SQL/Eventstore<li>**Query/Eventstore:** Enter the  query incase of DQL/SQL or enter the eventstore name incase if source type is eventstore<li>**Enr_key:** Enter the desired output representation. For example, '{$FirstName}.{$LastName}@net-mon.net'<li>**Enr_values**<ul> The following are two values<ul><li>**Annotate:** Static key value pair to be added to every row of enrichment bucket. For example: User risk,User occupation<li>**Translate:** Allows you to replace the column names of the query result. To replace enter <**column name>: <new column name**><ul>**$Occurrences: Count** In this case, the column name $Occurrences is replaced with $Count 

* Click **Submit** after writing the enrichment and it will be listed in the enrichment list.

:::(Info)
To check if enrichment has been added successfully, execute the query from the yml file to fetch enriched details. Enrichment will be applied to the field values mentioned in the enrichment bucket of yml file.

**Example:**

On executing the query from the above mentioned yml file, the list of enriched users will be displayed ( this is because in the given yml, the enrichment is been applied on users [refer $fields section], this will vary as per the enrichment bucket )

From the query result, you can further drill down to each entity in the result and verify the enriched details.
:::

