## Metadata_Start
## title: Managing Users
## original-url : https://docs.dnif.it/v91/docs/managing-users
## Metadata_End
User Management is the process of creating and maintaining a user store. User management establishes a user’s authorization to access secure resources, it also serves as a repository of identities and is the source of all identities in an organization. Access control is applied to regulate who can view or use resources in a particular environment.

**Cluster Administrator**

* The user created at the First time UI stage will be the Cluster Administrator. 
* A Cluster Administrator is the Super Administrator and will manage all the scopes that fall under the Cluster. 
* The user roles are assigned and managed by Cluster Administrators across all the scopes.  

**Example:**

* Times Group has multiple subsidiaries that are managed by them such as Times Music, Times Internet, Times Business Solutions etc. 
* In this case, a DNIF Deployment Scenario could be Time Group as a cluster and the various subsidiaries as various scopes within the Times Group cluster.

## How to add a New User?

* Hover on the **Administration** icon on the left navigation bar of the Home screen, from the options displayed select **Manage User**, the following screen will be displayed. 

![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28914%29.png){height="" width=""}

* Click **plus** icon on the top right corner of the screen to add a User.
* The **Users / Add User** screen displays the following fields:

![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28915%29.png){height="" width=""}

|Field Name|Description|
|---|---|
|Full name|Enter the full name of the user to be added|
|Organization|Select the organization of the User|
|Email Id|Enter the email id of the User|
|Phone Number|Enter the contact details of the User|
|Is Cluster Administrator?|Select **Yes**, to add this user as a Cluster Admin. If **No**, the User will be assigned privileges based on the Roles assigned.|
|Manage Access|You can assign roles to this added user.  Refer below **How to Assign Roles to User?**|

* Enter / Select all the above details and click **Invite**. You will receive an invitation in your inbox, click the link and set the password for login.  On successful login, you will be listed on the user list page.

## How to edit/delete a User?

![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28914%29.png){height="" width=""}

* To edit/delete the User details, click the required User from the list.

![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28524%29.png){height="" width=""}

* Validate the User details and click the **Edit** or **Delete** icon on the top right corner of the screen, to edit or delete the User details respectively.

## How to reset a user password?

![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28914%29.png){height="" width=""}

* To reset the password of the User, click on the required user from the list. The following screen is displayed.

![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28525%29.png){height="" width=""}

* Click the **Reset Password** button, a pop-up window will be displayed.
![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28526%29.png){height="" width=""}

* Click **Reset** to receive a reset password link in your inbox, click the link and reset the password to login.


## How to Assign Roles to a User?

* Once the user details are entered, Cluster Admin can assign roles from the Manage Access section. 

![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28525%29.png){height="" width=""}

* The first column displays the cluster name and the roles. The second column onwards are the different Scopes and their roles within that cluster 

* You can assign the following roles to users.

|Roles|Permission|
|---|---|
|Cluster Admin|Users with Cluster Admin access will be able to do the following:<li>Setup cluster<li>Manage GeoDB, SMTP, Extraction, Token<li>Scope, User, component management<li>Manage Workbook, Dashboard, Connected signal.<li>Manage Machine learning models.<li>Manage jobs, schedule jobs.<li>Manage Stream, Device.|
|Security Engineer|Users with Security Engineer access will be able to do the following:<li>Add/edit/delete all Dashboard<li>Add/edit/delete/schedule Workbook<li>Manage UBA<li>Manage signals<li>Manage Machine learning models<li>Create / revoke jobs<li>Manage Stream, Device|
|Security Analyst|Users with Security Analyst access will be able to do the following:<li>Add/edit/delete self created Dashboard<li>Add/edit/delete self created Workbook<li>View signals<li>View Machine learning models<li>View jobs<li>Manage self created jobs|
|Viewer|Users with View access rights will be able to view Dashboard, Signals and Machine Learning|

* By default, users will have the same roles at the Cluster level and Scope level. 

* Select **Custom** option at the cluster level to assign varied roles at Scope level. 

* Once the roles are defined click **Invite** at the top right corner of the page to send an invite to the user. 
