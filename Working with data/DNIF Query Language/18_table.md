## Metadata_Start
## title: _table
## original-url : https://docs.dnif.it/v91/docs/table
## Metadata_End
_table is a query directive used to restrict the result set to specific fields only for the purpose of display. It does not modify the result set and is typically used as the last query function in the pipeline to display only certain fields. 

Let us assume you have used the _fetch directive to retrieve all fields for each event in the event index, limiting the result set to the 5 latest events, using the query given  below:

```
_fetch * from event limit 5
```

Using the many DQL directives, you can perform complex computations and correlations in subsequent query functions (in a pipeline) on the fields displayed in the result set of the above query. However, at the end you may want to display only a limited set of useful fields. This is where the _table directive can be useful.

The main reason behind the inclusion of this directive is to create and display widgets. While creating a widget, you can specify a complex DQL query to perform calculations and correlations. At the end you can select which fields to display in the widget (table) using the _table directive.

The _table directive can also be used to specify the order in which fields are displayed. The order in which these fields are displayed, is the same as the order in which they are specified in a comma separated list in the table query function

**Syntax**

```
_table <field1>,<field2>....
```

Here,

<field1>,<field2>... can be data store fields (example $LogType) or computed (derived)  fields (example count_unique)
    
![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28142%29.png){height="" width=""}
    
**Example 1**
**Take a look at the example given below:**    
 
```
_fetch * from event limit 3
>>_checkif str_compare $SrcCN eq 'US' include
>>_table $LogType, $SrcCN, $EvtLen
```
    
Here:
   
The _fetch directive retrieves all fields for each event in the event index. The result set is limited to the latest 3 events. The output is as shown below:
    
![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28143%29.png){height="" width=""}
    
As all fields are not visible in the above image, the $SrcCN field is shown below separately: 

![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28144%29.png){height="" width=""}
    
 In the pipelined query function f2, the _checkif directive uses the keyword str_compare to compare two string values. It checks whether the value in the $SrcCN field is equal to US using the eq keyword. The keyword include is used to include, in the result set, the rows where this condition is satisfied.The output is as shown below:

![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28146%29.png){height="" width=""}

Only 2 of the 3 events returned by the _fetch query function have $SrcCN as US. Hence the result set of the checkif query function (shown above) has only 2 events.

In the pipelined query function f3, the _table directive restricts the result set to show only 3 fields: $LogType, $SrcCN, and $EvtLen. The output is as shown below:
    
![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28147%29.png){height="" width=""}
    
:::(Info) (Note)
The _tabledirective does not modifiy the result set. It is a pass through directive. 
In the above example, if you add an  _export query function in the pipeline (as the last query function), it will email the result set of the _checkifquery function and not the result set of the _table query function. 
:::
    
    
