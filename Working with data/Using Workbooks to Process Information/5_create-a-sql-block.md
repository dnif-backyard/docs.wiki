## Metadata_Start
## title: Create an SQL Block
## original-url : https://docs.dnif.it/v91/docs/create-a-sql-block
## Metadata_End
DNIF supports query processing and analysis with SQL. You can interpret the data using SQL for targeted analysis and fetch relevant data.

* SQL Block could be the first block to be added in Workbook.
* The output data from the SQL block can be used as an input to other blocks such as DQL / Code / Signal block etc to generate an output. 
* All the standard SQL functions and operations are allowed.

## How to add an SQL Block?

* Hover on the **Workbooks** icon on the left navigation bar, it will display the folder wise view of existing workbooks in the cluster.
![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28613%29.png){height="" width=""}

* Click the **plus** icon at the top right corner of the Workbooks list page to create a new workbook, the following screen is displayed.
![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28614%29.png){height="" width=""}

* Click the **plus** icon on the Workbook page and select SQL Block from the list, the following screen will be displayed.

![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28615%29.png){height="" width=""}

    *   SQL Block
        ![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28616%29.png){height="" width=""}

* Enter the query and click **Run** to execute the query, the result dataset will be displayed. 

![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28617%29.png){height="" width=""}

```
Example: SELECT * FROM NETWORK-FIREWALL WHERE $Duration=1h;
```

In the above example, the query result is displaying all the details of network firewall data within an hour.

* Click **Information** icon, to view log details. You can view the log details in JSON and TABLE format.
![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28618%29.png){height="" width=""}

Click **Copy**  icon, to copy the details to clipboard.


## SQL Block Functions

|Icons|Functionality|
|---|---|
|![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28619%29.png){height="" width=""}|Used to filter the query result based on your requirement.|
|![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28620%29.png){height="" width=""}|User to delete the block|

For more details on Workbooks refer [Create a Workbook](/v91/docs/using-workbooks-to-process-information){target="_blank"}.
