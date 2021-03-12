## Metadata_Start
## title: _trigger
## original-url : https://docs.dnif.it/v91/docs/trigger
## Metadata_End
_trigger is a query directive typically used to perform an action in response to an event or an investigation conducted. It can be used to send email alerts, or make API calls to perform an action on an external system.

The _trigger directive allows you to:

* Send an email notification/alert using a custom email template, by either specifying the email addresses directly, or by specifying the name of a DNIF notification group
* Trigger a function in an installed (trigger) plugin to make an (external) API call to perform an action.

**Syntax**

```
_trigger [template_email | template_group] <package_name_slug> <{email_template_slug}> [notify_email ] <{email-ID_1, email-ID_2...email}>
```
```
_trigger api [slack | <custom-plugin>] <{channel}, {message}, {$Field}>
```

**template_email**

The _trigger directive uses the template_email keyword to send a customized email. It uses a template which can be created and stored in the DNIF repository. The template_email option must be used with the notify_email keyword. The email is sent to the list of (comma separated) email addresses specified in the query.

For our example given below, we have created and used the template response_code_404_template shown in the image below:

![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%2890%29.png){height="" width=""}

Take a look at the example given below:

```
_fetch * from event where $EventID=404 limit 1
>>_trigger template_email ibruk_test response_code_404_template notify_email <email address>
```

The _fetch query function retrieves all fields for each event in the event index, where $EventID is 404 (Event ID in DNIF corresponds to the response code). The result set is limited to the (1) latest event satisfying the where clause. The output is as shown below:

![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%2891%29.png){height="" width=""}

In the above image, as the entire output is not visible, few fields are shown below separately:

![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%2892%29.png){height="" width=""}

In the pipelined query function, the _trigger directive uses the template_email and notify_email keywords to send an email to the specified email address. This email uses the template response_code_404_template present (already created) in the package ibruk_test. The output is as shown below:

![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%2893%29.png){height="" width=""}

The email received is as shown below:

![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%2894%29.png){height="" width=""}

## template_group

The _trigger directive uses the template_group keyword to send a customized email. It uses a template that can be created and stored in the DNIF repository. The template_email option must be used with the notify_group keyword. The email is sent to all the members (email addresses of the members) of the notification group specified in the query.

:::(Info) (Note)
A notification (NOTIF) group is a group (in DNIF) comprising of  names and email addresses of its members. 
:::

Take a look at the example given below:

```
_fetch * from event where $EventID=404 limit 1
>>_trigger template_group ibruk_test response_code_404_template notify_group nm_team
```

This query is the same as the one given for notify_group. The only difference is that, in this case, the email is sent to all members of the notification group nm_team.

You can use either the notify_email option to send the email to the list of email addresses specified in the query, or the notify_group option to send the email to all members of the notification group specified in the query.

## api

The _trigger directive uses the api keyword to trigger a function in an installed plugin to make an (external) API call to perform an action.

:::(Info) (Note)
Only trigger plugins can be used with the _trigger directive. Trigger plugins are prefixed with trigger-

They must be downloaded/cloned and configured before they can be used in the trigger query function.
:::

**Example 1: Using the directive with the Slack plugin**

Here, the api keyword is used to send a message on Slack.
Take a look at the example given below:

```
_fetch * from event where $Intel=True limit 1
>> _trigger api slack chan_write devops, Source found positive in Intel check , $SrcIP
```

Here

The _fetch query directive retrieves all fields for each event in the event index where $Intel is True. The result set is limited to the the (1) latest event. The output is as shown below:

![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%2899%29.png){height="" width=""}

In the above image, as the entire output is not visible, $SrcIP is shown below separately:

![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28100%29.png){height="" width=""}

In the pipelined query function, the _trigger directive uses the api keyword to trigger the chan_write function of the Slack plugin. Three parameters passed to this function: message, channel and field name.The message Source found positive in Intel check along with the field $SrcIP is sent to Slack on the devops channel. The output is as shown below:

![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28101%29.png){height="" width=""}

The message is visible on the Slack API as shown below:

![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28102%29.png){height="" width=""}

Example 2 - fortigate plugin

Take a look at the example given below:

```
_fetch * from event where NOT $SrcCN=IN AND $AtkClass=bad-unknown AND $LogType=DPI AND $Duration=1h group count_unique $SrcIP limit 100
>>_checkif int_compare count_unique > 10 include
>>_trigger api fortigate blocksource $SrcIP
```

Here,

The _fetch query directive retrieves all the fields for each event in the event index that has been received and stored in the last one hour ($Duration=1h) and where:

1. $SrcIN (source country) is not IN (India)
2. $AtkClass is bad-unknown and
3. $LogType is DPI

The result set is grouped by unique values of $SrcIP (source IP) along with with a count (count_unique) for each group. The result set is sorted in the descending order of count_unique (by default). It is then limited to 100 rows. The output is as shown below:

![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28103%29.png){height="" width=""}

In the pipelined query function (f2), the _checkif directive uses the int_compare keyword to compare two integer values. It checks whether the value in the count_unique field is greater than 10 using the ‘>’ symbol. The keyword include is used to include all the rows where this condition is satisfied in the result set . The output is as shown below:

![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28104%29.png){height="" width=""}

In the pipelined query function (f3), the _trigger directive uses the api keyword to call the blocksource function in the fortigate plugin. This function takes the source IP address as a parameter and makes an API call to block the source IP address on the firewall. The output is as shown below:

![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28106%29.png){height="" width=""}

:::(Info) (Note)
Another use of the _trigger directive can be in pipeline with the _lookup directive. In the above example, the _lookup directive can be used to cross validate the threat status of the IP address from multiple third party databases. Once the threat is proven beyond doubt (IP address is malicious), the ip address can be blocked on the firewall using the _trigger directive.
:::

