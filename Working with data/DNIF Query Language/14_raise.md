## Metadata_Start
## title: _raise
## original-url : https://docs.dnif.it/v91/docs/raise
## Metadata_End
Helps to raise modules and incident from the data set and send instant alerts / notification on the gathered data

The **_raise** query directive helps an analyst raise modules and incidents from a filtered dataset. This directive can also be used for sending instant email notifications or alerts based on the insights gathered from the data.

The **_raise** directive allows you to:
Raise modules created in DNIF
Raise incidents against one or more modules
Send an email notification/alert by either specifying the email addresses directly or by specifying the name of a DNIF notification group.

**Syntax:**

```
_raise [module|notify_group|notify_email|incident] value 
_raise module <module_name> <module_weight>
_raise incident <incident-name> match #labelA.key AND #labelB.key | #labelC.key AND #labelD.key
_raise notify_email <email-address-1>, <email-address-2>, …
_raise notify_group <slug-name-of-group>
```

## _raise [function]

Here,

**module:** Raises an existing module
**incident:** Raises an incident against one or more modules
**notify_email:** Sends an email to the email ID(s) specified
**notify_group:** Sends an email to multiple email ID(s) using a single notification group name.

### module

The **_raise** directive uses the module keyword to raise an existing module.

A module is basically a name assigned to a group of events that together represent a potential threat. Multiple events are correlated to check for suspicious activity. For example, several failed login events from the same user/machine in a relatively short time interval could indicate a brute force attack. To address this, a module is first created in DNIF for a brute force attack and then raised against the particular user/IP address as and when there is a potential threat.

To make this dynamic, typically, the **_raise module** function is a part of a workbook query.

```
module | incident | notify_email | notify_group
module <package_slug> <module_slug> $EventName <module_weight> <retention_time>
module <package_slug> <module_slug> $EventName <module-weight> <retention-time> [ notify_email | notify_group ]
incident <incident_name> match <label1>.$EvtName [AND <label2>.$evtName> [ |  <label3>.$EvtName AND <label4>.$EvtName ] ]
incident <incident_name> match <label1>.$EvtName [AND <label2>.$evtName> [ |  <label3>.$EvtName AND <label4>.$EvtName ] ] [ notify_email | notify_group ]
notify_email <emailaddress1>, <emailaddress2>
notify_group <notification_group_slug>
```
:::(Info) (**Note:**)
A module is first created in the DNIF repository ( inside a package) before it can be raised using the **_raise directive**.
:::

### Scenario

Consider the case of a reconnaissance attack on a website. The hacker (user/source IP address) attempts to connect to your website and discover your internal website file structure by trying out multiple URL(s) to access these files. The attempts for which no file exists return an HTTP response code of 404 (site not found). A large number of these 404 responses could indicate such an attack.

By accessing the internal file structure, the hacker attempts to get to your database configuration file, which contains the login credentials for the database. The same user/source IP address now logs in to your database. This sequence of events could be a sign of a progressive threat. Security/protection against such a scenario could be implemented in DNIF using multiple modules and incidents.

The example below represents just one part (module) of this scenario.

A module response code 404, in the package ibruk_test, has been created in DNIF as shown below:

![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28136%29.png){height="" width=""}

The Event type is $SrcIP as shown below:

![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28139%29.png){height="" width=""}

The context query of this module (specified while creating it) is as shown below:

```
_fetch * from event where $Duration=1d AND $SrcIP = _EventName_ limit 100
```

Here, the _fetch query directive retrieves all fields for each event in the event index that has been created and stored in DNIF in the last 1 day ($Duration=1d) and where $SrcIP is as specified while raising the module later on. The _EventName_ keyword is used to keep the value of $SrcIP dynamic.

**Raising the module**
Take a look at the example given below:

```
_fetch * from event where $EventID=404 AND $LogType=WEBSERVER AND $Duration=1d limit 1
>>_raise module ibruk_test response_code_404 $SrcIP 3 24h
```

Here:

The _fetch directive retrieves all fields for each event in the event index that has been created and stored in DNIF in the last 1 day ($Duration=1d) and where the $EventID is 404 (Event ID in DNIF corresponds to the response code) and $LogType is WEBSERVER. The result set is limited to the latest event satisfying the where clause. The output is as shown below:

![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28148%29.png){height="" width=""}

In the above image, as the entire output is not visible, the $SrcIP field is shown below separately:

![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28149%29.png){height="" width=""}

In the pipelined query function, the _raise directive uses the module keyword to raise the existing module, response_code_404, present in the package ibruk_test for (against) the value of $SrcIP (which corresponds to the event type used while creating the module in the DNIF repository) present in the result set of the _fetch query function. A weightage (severity) of 3 is assigned to the raised module and the retention time is set to 24 hours (24h).

In this case,

* weightage represents the severity of the raised module. You can assign any weightage (severity) between 1 and 10 for a raised module. The significance of this parameter is as defined (chosen) by the user. It is not explicitly specified or configured. The user can choose to have either 1 or 10 as the highest severity. It is recommended to follow the same scale for all modules.
* retention time refers to time for which another module will not be raised (against the same existing module in the repository) for the same source IP address (event type). You can however, raise a module for a different value of $SrcIP or for a different field (event type) within that time interval.

The output is as shown below:

![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28150%29.png){height="" width=""}

As per the syntax, the event type used in this case is $SrcIP.

![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28151%29.png){height="" width=""}

:::(Info) (Note)
A query function written using the  _raise directive is a pass-through. It does not alter the result set returned by the previous query function.

Instead of a source IP address, you ca use any of the fields as event type. However, this should be the same as the event type specified while creating the module ( including its context query).
:::


