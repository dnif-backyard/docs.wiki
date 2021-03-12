## Metadata_Start
## title: Create a Workbook
## original-url : https://docs.dnif.it/v91/docs/createworkbook
## Metadata_End
Workbooks can be used to process information for investigations, auto-detection and profiling using various blocks such as Search, DQL, Code, Text, and Visual etc. You can identify or investigate events or observations that raise a suspicion and can also automate these queries to run at an interval or on demand as per requirement. 
    
* Workbooks are an elegant way to run jobs without the hassle of writing the same queries repeatedly.
* A single workbook can have multiple blocks and these multiple blocks will be automatically executed one after the other. A workbook with multiple blocks will be considered as a single use case.
* A workbook with multiple queries can be saved and used as an input for another workbook. i.e. you can call a workbook from another workbook.
* The workbook comprises of the following blocks:

    * **DQL Block**: Used to manually write DQL queries, multiple DQL Blocks can be added in a Workbook.
    * **Search Block**: Used to build DQL queries by selecting the predefined directives, filters, functions etc 
    * **SQL Block**: Used to manually write queries in SQL.
    * **Code Block**: You can write a python code to manipulate the data and generate a new output using python.  
    * **AI Block**: To accelerate and automate the process of identifying a potential threat by adding the identified incident as a signal.
    * **Visualization Block**: The visualization block will display the result of the queries executed in a graph or chart format.
    * **Text Block**: Used to write descriptions, steps, use cases for the workbook that helps you to understand everything about workbook
The editor supports markdown format. 
    * **Signal Block**: Signals are triggered via Workbooks i.e. as per the logic set in its query. On executing a query via workbook and if there are any threat related data such as types of attacks etc, a signal will be triggered 

:::(Info) (Note)
Workbooks can be scheduled on an on-demand basis or streamed at a definite interval as per requirement. 
:::
## How to view Workbooks?

* Hover on the Workbooks icon on the left navigation bar, it will display the folder wise view of existing workbooks in the cluster.
![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28925%29.png){height="" width=""}

The following fields appear in the workbook list:

|Field Name|Description|
|---|---|
|Workbook Name|The name of the workbook |
|Author|The name of the user who created the workbook|
|Cost|The approximate cost incurred to process a workbook|
|Last Run|The last time stamp when the workbook was executed|
|Duration|The duration taken to process a workbook|
|![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28560%29.png){height="" width=""}|Indicates that the workbook is scheduled
|![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28561%29.png){height="" width=""}|Click this to delete the specific workbook|
|![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28563%29.png){height="" width=""}|Indicates the Workbook is streamed. **Note:** By default, streamed workbooks are automatically executed every 30 minutes.|
|![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28566%29.png){height="" width=""}|Used to create a new workbook|
|![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28567%29.png){height="" width=""}|Used to search for an existing workbook|
|![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28568%29.png){height="" width=""}|Used to refresh and display the updated workbook list

## How to create a Workbook?

* Click the search icon on the left navigation bar or click the **plus** icon at the top right corner of the Workbooks list page to create a new workbook, the following screen is displayed.

![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28926%29.png){height="" width=""}

* To edit the workbook name click **/drafts/ Untitled Workbook** on the top left corner of the screen and enter a name of your preference.
    * The first part of the Workbook name indicates the folder where the workbook will be saved. You can also create your own folder by clicking the plus sign at the end of the folder list. 

* Click the **plus** icon on this page to add the required blocks to your Workbook.
![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28586%29.png){height="" width=""}


:::(Info) (Note)

* The first Block to be added in a Workbook should always be a Search Block / DQL Block / SQL / Text Block.

* Code, Signal, Visualization Blocks can be added only after adding a Search Block / DQL Block

* All query results will be retained only for an hour. 
:::

* Once you have added all the required blocks in the Workbook. Click **Save**, to save your Workbook.

## Workbook Functions
The following table describes the various icons on the Workbook page.

|Field|Description|
|---|---|
|![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28579%29.png){height="" width=""}|Used to [add Workbook parameters](/v91/docs/add-parameters-to-workbook){target="_blank"}|
|![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28580%29.png){height="" width=""}|Used to revoke the executed query.
|![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28581%29.png){height="" width=""}|Used to save the Workbook|
|![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28582%29.png){height="" width=""}|Delete a Workbook|
|![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28595%29.png){height="" width=""}|Used to download a Workbook|
|![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28584%29.png){height="" width=""}|Used to [schedule a Workbook](/v91/docs/schedule-a-workbook){target="_blank"}|


