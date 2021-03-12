## Metadata_Start
## title: Manage Jobs
## original-url : https://docs.dnif.it/v91/docs/manage-jobs
## Metadata_End
Jobs allow you to track every detail about all the workbook jobs at a single source. It displays the list of all the completed, running and pending workbook jobs. A glance at the job management page will help you plan as per the query capacity so that there are no overloads or not too many queries are in pending state. Managing jobs, ensures that processes execute efficiently and have reduced wait times. It ensures that resources are used efficiently so that there is an increased throughput to maximize output on bottleneck resources.

## How to view Jobs and classifications?

* Hover on the **Administration** icon on the left navigation bar of the Home screen, from the options displayed select **Manage Jobs**, It displays all the jobs in the following three states:

### Running Jobs
This includes all the jobs that are in the process of executing jobs. 

![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28676%29.png){height="" width=""}

* It displays the following details:


|Field|Description|
|---|---|
|Workbook|It displays the workbook name|
|Job type|It displays the type of job i.e. whether it is a python block, DQL block etc.|
|Initiator|It displays the name of the job initiator.|
|Cost|It displays the cost incurred to complete the job.|
|Revoke|Click this button to revoke the particular job.|


### Pending Jobs
Pending jobs are the ones that exceed the estimated threshold for data retrieval on query execution. 

![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28733%29.png){height="" width=""}

* It displays the following details:

|Field|Description|
|---|---|
|Workbook|It displays the workbook name|
|Job type|It displays the type of job i.e. whether it is a python block, DQL block etc.|
|Initiator|It displays the name of the job initiator.|
|Cost|It displays the cost incurred to complete the job.|
|Remove|Click this button to remove the particular job from the list.|

### Completed Jobs
This includes all the completed and failed jobs. List includes the following details :

![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28677%29.png){height="" width=""}

* It displays the following details:

|Field|Description|
|---|---|
|Workbook|It displays the workbook name|
|Job type|It displays the type of job i.e. whether it is a python block, DQL block etc.|
|Initiator|It displays the name of the job initiator.|
|Runtime|It displays the duration taken to complete the job|
|Cost|It displays the weightage of the query as per the duration to complete the job.|

The color indicators on screen are described in the below table:

|Field|Description|
|---|---|
|Green|Indicates the job is completed. The width of the stroke corresponds with the runtime of the block, hover on the stroke to view additional details for the block|
|Orange|Indicates the job is pending, hover on the stroke to view additional details for the block|
|Red|Indicates the job is failed,  hover on the stroke to view additional details for the block|
|Blue|Indicates there is some error or some other issue, hover on the stroke to view additional details for the block.| 


:::(Info)
* Pending jobs and Running jobs can be revoked and removed from the list.
* You can click the **Refresh** icon to refresh the page
:::
