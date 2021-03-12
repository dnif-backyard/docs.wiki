## Metadata_Start
## title: Add Parameters to Workbook
## original-url : https://docs.dnif.it/v91/docs/add-parameters-to-workbook
## Metadata_End
Workbook parameters can be referred to as the input to conditions that are used to filter query results or to provide input queries. This section helps you to add parameters to a Workbook.

## How to add parameters to workbook?

* Hover on the **Workbooks** icon on the left navigation bar, it will display the folder wise view of existing workbooks in the cluster.

![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28550%29.png){height="" width=""}

* Click the **plus** icon at the top right corner of the Workbooks list page to create a new workbook, the following screen is displayed.

![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28552%29.png){height="" width=""}

:::(Info) 

* Enter a query and execute the same, the results will be displayed.

* Parameters will be applied to the query result columns.
* Multiple parameters can be added to a single workbook
:::
* Click **Parameters** icon on the top right corner of the screen to add parameters to a Workbook.

![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28625%29.png){height="" width=""}

**Add parameters** bar is addedd, click this to define parameters for the Workbook.

![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28626%29.png){height="" width=""}

|Field Name| Description|
|---|---|
|Name|Enter a parameter name for the Workbook. Workbook field value to be parameterised|
|Field Type|Indicates the field type.By default, the field type displayed is **Text**|
|Default Value|Enter the parameterized value|

Click the Save icon to save the details, the parameter value added will be displayed above the query section of the workbook.

![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28865%29.png){height="" width=""}

Now, you can apply this paramater anywhere in query in the following format
**AND $columnname={{Parameter name}}**

**Example**
```
_fetch * from event where $Stream=FIREWALL AND $EvtLen={{EventLength}} limit 1d
```
*The above output will fetch and display only the details as per the value set in EventLength parameter.*

:::(Info)

* During Signal investigations, you can directly send a parameter value on demand and invoke the workbook. 
:::

