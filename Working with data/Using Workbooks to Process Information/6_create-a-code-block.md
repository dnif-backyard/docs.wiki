## Metadata_Start
## title: Create a Code Block
## original-url : https://docs.dnif.it/v91/docs/create-a-code-block
## Metadata_End
Code Block also known as a Python Block is used to manipulate the data and generate a new output using python. 

* The Python block is a dependent block, so you mandatorily need an input data source from the DQL / Search block.
* The output data from the DQL / Search block will be used as an input to the Python block to manipulate and generate an output. 
* It is a restrictive shell, no imports or invocations are allowed. Only standard pythonic functions and operations are allowed.

## How to add a Code Block?

* Hover on the **Workbooks** icon on the left navigation bar, it will display the folder wise view of existing workbooks in the cluster.
![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28599%29.png){height="" width=""}

* Click the **plus** icon at the top right corner of the Workbooks list page to create a new workbook, the following screen is displayed.
![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28600%29.png){height="" width=""}

* Click the **plus** icon on the Workbook page and select **Code Block** from the list, the following screen will be displayed.
![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28601%29.png){height="" width=""}

The python block should be added in the following format:
![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28603%29.png){height="" width=""}

```
def transform(inward_array):
   for log in inward_array:
       for k,v in list(log.items()):
           if v == None:
  del log[k]
   return inward_array
```

|Code|Description|
|---|---|
|def|It is used to define a function and is a mandatory part of the block. For more information refer [https://docs.python.org/release/3.0/](https://docs.python.org/release/3.0/){target="_blank"}|
|Inward Array|Enter the input value from the previous block (DQL) here|
|List|The list that needs to be manipulated as per your requirement. In the above example, all the v= none columns will be deleted from the list.|
|Return inward array|This is also a mandatory field, this would be the result of the manipulations done. It is also mandatory that the return format and the inward format should match.| 

* Enter the query and click **Run** to execute the query, the result dataset will be displayed. 

![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28606%29.png){height="" width=""}

* Click  **Information** icon, to view log details. You can view the log details in JSON and TABLE format.

![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28612%29.png){height="" width=""}

* Click **Copy** icon, to copy the details to clipboard.

## Code Block Functions

|Icons|Functionality|
|---|---|
|![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28608%29.png){height="" width=""}|Used to execute the query|
|![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28609%29.png){height="" width=""}|Used to revoke the executed query.|
|![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28610%29.png){height="" width=""}|Used to filter the query result based on your requirement.|
|![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28611%29.png){height="" width=""}|Used to delete a block|

For more details on Workbooks refer [Create a Workbook](/v91/docs/using-workbooks-to-process-information){target="_blank"}.
