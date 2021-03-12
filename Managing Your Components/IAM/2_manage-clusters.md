## Metadata_Start
## title: Manage Clusters
## original-url : https://docs.dnif.it/v91/docs/manage-clusters
## Metadata_End
A DNIF Cluster is a group of DNIF components that are configured and implemented to manage end to end data ingestion, evaluation and visualization. A single DNIF cluster deployment is a combination of the Core, Datanode, and Adapter. You can have multiple clusters in your organization based on organizational strength. Each Cluster defines which applications or other workloads should be running, access levels, resources made available for them, and other configuration details.

:::(Info) (Note)
* A Single DNIF cluster can have multiple components.
* Scopes are logical partitions within a cluster and there can be multiple scopes within a cluster.
* All these multiple clusters can be managed through a single console.
* Only a Cluster admin will have access to multiple scopes.
* Scopes within the cluster are totally independent and are not interrelated.
:::

**Example:**

* Times Group has multiple subsidiaries that are managed by them such as Times Music, Times Internet, Times Business Solutions etc. 
* In this case, a DNIF Deployment Scenario could be Time Group as a cluster and the various subsidiaries as various scopes within the Times Group cluster.

## How to add Clusters?

* Hover on the **Administration** icon on the left navigation bar of the Home screen, from the options displayed select **Manage Clusters**, the following screen will be displayed.

![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28723%29.png){height="" width=""}

Click **plus** icon to add a Cluster. The following **Add Cluster** screen is displayed. 

![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28859%29.png){height="" width=""}

* Enter the IP address of the Core and click **Connect**

:::(Info) (Note)
The IP address of the Core can be a Private/ Public IP
:::

![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28481%29.png){height="" width=""}

* Enter a cluster name and click **Next**, the License set up screen will be displayed as follows:

![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28482%29.png){height="" width=""}

* Enter the License key in the field provided by DNIF and click **Validate**.

:::(Info) (Note)
You will receive your license key offline, won’t be able to proceed further without a valid license key.
:::

![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28725%29.png){height="" width=""}

* Select the check box for End User License Agreement (EULA), I accept the terms and license agreement and click **Finish**.
* All the added Cluster(s) will be listed in the **Cluster Management** screen showing the status as **Active**.

![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28723%29.png){height="" width=""}

* If the Cluster has not been added successfully, then the status will be displayed as **Inactive**. Click the **Inactive** link to update cluster details and successfully add a cluster.

:::(Info) (Notes)
* All the Clusters added will also be displayed under the **Manage User** section.
* You can switch between different clusters and scopes by clicking on the **Cluster name/ Scope name** displayed on top right corner of the screen. 
:::
