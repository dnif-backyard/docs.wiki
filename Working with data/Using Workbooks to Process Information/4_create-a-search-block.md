## Metadata_Start
## title: Create a Search Block
## original-url : https://docs.dnif.it/v91/docs/create-a-search-block
## Metadata_End
Search block has been added to create queries by selecting the predefined directives, filters, functions etc. This query builder is an intelligent query processing feature which helps to form queries for new users without prior knowledge of the DQL. The DNIF Query GUI interface lets you search through the data gathered and collated by DNIF. This section introduces you to the various elements and query directives you can use to work with this interface.

## How to add a Search Block?

* Hover on the **Workbooks** icon on the left navigation bar, it will display the folder wise view of existing workbooks in the cluster.

![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28576%29.png){height="" width=""}

* Click the **plus** icon at the top right corner , the following **Search GUI** screen will be displayed.

![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28630%29.png){height="" width=""}

* You can now select streams while building a query using the search block. Select the stream, filters, and set the duration to fetch details

|Field Name| Description|
|---|---|
|**Filter**|Below are the Filter functions|
|$Stream|Select the required stream filter|
|Operators|The valid boolean operators for search result are:<li>**AND:** The AND operator displays a record if all the conditions separated by AND are TRUE.<li>**NOT:** The NOT operator displays a record if the condition(s) is NOT TRUE.|
|Field|Select the required field|
|Expression|Select the required operator expression<ul>The values are:<li>=    Equal to<li>>    Greater than<li><    Less than|
|Value|Enter the required value as per the selected field|
|**Aggregate**| Below are the Aggregate Functions|
|Select Type|Performs arithmetic functions on a specified field in the entire result set.<ul>The values are:<li>**Sum:** Summation of the specified compute field in the entire result set.<li>**Min:** Minimum value of the specified compute field in the entire result set.<li>**Max:** Maximum value of the specified compute field in the entire result set.<li>**Avg:** Average of the specified compute field in the entire result set.<li>**Count_unique:** Counts the rows in each group.|
|Select Field Value|Select the specific field on which the arithmetic function should be performed.|
|Filter Result ![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28632%29.png){height="" width=""}|Used to filter the query result based on your requirement.|
|Rows|Select number of rows to be displayed.|
|Duration|It will allow you to select a time range based on your requirement.<li>**Last one day:** Displays the signals raised during the last one day.<li>**Last hour:** Displays the signals raised during the last one hour.<li>**Last thirty minutes:** Displays the signals raised during the last thirty minutes.<li>**Last day:** Displays the signals raised during the last 24 hours<li>**Last week:** Displays the signals raised during the last week<li>**Last month:** Displays the signals raised during the last month<li>**Custom Range:** Allows you to set a customized date and time range as per your requirement.|
|![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28633%29.png){height="" width=""}|Used to delete a block|

* Select/Enter the required fields to build your query and click **Run**, the following screen is displayed

![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28648%29.png){height="" width=""}

* Click **Information** icon, to view log details. You can view the log details in JSON and TABLE format.

![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28558%29.png){height="" width=""}

Click **Copy** icon, to copy the details to clipboard.

For more details on details on Workbooks, refer [Create a Workbook](/v91/docs/using-workbooks-to-process-information){target="_blank"}

