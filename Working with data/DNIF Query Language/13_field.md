## Metadata_Start
## title: _field
## original-url : https://docs.dnif.it/v91/docs/field
## Metadata_End
_field is a query directive used to add additional custom fields to your result set. In most cases, certain operations are performed on the existing fields to create new fields. The new fields are only added to the result set and not in the actual index specified in the where clause.


The _field directive allows you to create new fields by:

* adding or subtracting time from the current timestamp or an existing timestamp field.
* using if-then and switch-case logic/conditions on existing fields.
* performing simple arithmetic operations on existing fields.
* calculating difference between two timestamps in days/minutes/hours.
* assigning a static string or concatenation strings.
* converting an IP address from network to ascii format or vice-versa.

**Syntax**

```
_field <$NewField> [function]
```

**function:**

**time_delta | string | if_then | switch_case | expr | diff_day | diff_minute | diff_hour | concat | source_ntoa | source_aton**

**time_delta** [ @now | $field ] [ + | - ] [ d | m | h | M ] 
**string** staticstring 
**if_then** $field,[“value1”,value2”,...],”Value when true”,”Value when false” 
**switch_case** $field1 [“Value1a”, “Value1b”, …]: ”Name1” ;[“Value2a”, “Value2b”, …]: ”Name2” ; default “name for all other cases” ] 
**expr** expression 
**diff_day** $field1,$field2 
**diff_hour** $field1,$field2 
**diff_minute** $field1,$field2 
**concat** [ $field1 | ”string” ] + [ $field2 | “string” ] + …. 
**source_aton** $field1 
**source_ntoa** $field1

Here,

* time_delta: Adds or subtracts time from the current timestamp or an existing field
* string: Stores the specified (static) string in a new field
* if_then: Uses if-then logic on an existing field to create a new field
* switch_case: Uses switch-case logic on an existing field to create a new field
* expr: Performs simple arithmetic calculations on an existing field
* diff_day/diff_minute/diff_hour: Calculates the difference between two timestamps in days, minutes or hours
* concat: Concatenates multiple values or existing fields to create a new field
* source_ntoa/source_aton: Converts an IP address from network to the ASCII format and vice versa

:::(Info) (Note)
When multiple _field query functions are piplined, a newly created field for one field query function can act as an existing field  for the subsequent query function.
:::

**time_delta**

The _field directive uses the time_delta keyword to create new fields by adding or subtracting specified quantums of time from the current timestamp or any existing timestamp field

Take a look at the example given below

**Current timestamp**

```
_fetch $CNAMTime, $EvtLen from event where $LogType=FIREWALL limit 5
>>_field $TimeD time_delta @now + 7d
```

Here:

The _fetch directive retrieves 2 fields: $CNAMTime and $EvtLen for each event in the event index, where $LogType is FIREWALL. The result set is limited to the 5 latest events satisfying the where clause. The output is as shown below:

![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28107%29.png){height="" width=""}

In the pipelined query function, the _field directive uses the time_delta keyword to create a new field, $TimeD, in the result set with a value equal to the current timestamp (@now keyword ) plus 7 days. The output is as shown below:

![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28108%29.png){height="" width=""}

As seen in the above image, a new field, $TimeD, has been added to the result set of the _fetch query function. As this query was executed at 10:41 am (roughly) on 5th July, 2018 (now) in IST (timezone), the UTC (timezone) equivalent is 5:11 am on 5th July, 2018. Hence, the $TimeD field shows a timestamp of 5:11 am on 12th July 2018 (7 days added). It uses the YYYY-MM-DDThh:mm:ss.SSS format.

:::(Info) (Note)
This function has added the same ( static)  value for all events as it is relative to the current timestamp and not to an existing field.
:::

**Existing** 

**Take a look at the example given below:**

```
_fetch $CNAMTime, $LogType, $DstPort from event where $LogType=FIREWALL limit 5 
>>_field $TimeD time_delta $CNAMTime + 5d
```

Here:

The _fetch directive retrieves 3 fields: $CNAMTime, $LogType and $DstPort for each event in the event index, where $LogType is FIREWALL. The result set is limited to the 5 latest events satisfying the where clause. The output is as shown below:

![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28110%29.png){height="" width=""}

In the pipelined query function, the _field directive uses the time_delta keyword to creates new a field, $TimeD, in the result set with a value equal to the $CNAMTime of each event plus 5 days. The output is as shown below:

![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28111%29.png){height="" width=""}

Internally, $CNAMTime is stored in UTC but displayed in the local timezone (here, IST) in the format MM.DD.YYYY hh:mm:ss (AM/PM) format, as shown in the image above (internally, milliseconds are also stored). The $TimeD field is created with 5 days added to the $CNAMTime of each event. The $TimeD field is displayed in UTC (timezone) in the YYYY-MM-DDThh:mm:ss.SSS format. Observe the difference in seconds (and milliseconds) across events.

The _field directive uses the if_then keyword to create new fields by applying the if-then logic to existing fields.

Basically, if the specified condition is satisfied on an existing field, then a new field is created with the first specified value; else, it is created with the second specified value.

**if_then**

```
_fetch $LogID, $EvtLen, $SrcCN from event where $LogType=FIREWALL limit 5 >>_field $TestCN if_then $SrcCN,["IN","CN"],"Yes","No"
```

Here:

Basically, if the specified condition is satisfied on an existing field, then a new field is created with the first specified value; else, it is created with the second specified value.

Take a look at the example given below:

The _fetch directive retrieves 3 fields: $LogID, $EvtLen and $SrcCN (source country) for each event in the event index, where $LogType is FIREWALL. The result set is limited to the 5 latest events satisfying the where clause. The output is as shown below:

![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28112%29.png){height="" width=""}

In the pipelined query function, the _field directive creates new a field, $TestCN. This is a user defined name for a new field—test country, as the source country field in the result set is being tested here using the if_then keyword. $TestCN is set to Yes if the source country of the event is either IN or CN. If not, $TestCN is set to No. The output is as shown below:

![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28113%29.png){height="" width=""}

The last 2 rows have the source country as IN and CN respectively, hence the corresponding values in the $TestCN field are Yes. The first three rows don’t have a source country specified. Hence the corresponding values in $TestCN are No.

:::(Info) (Note)
In the if condition, you can specify one or more values ( integer or string), enclosed in double quotes (") and separated by a comma. 

If the existing field being tested is not part of the result set of the previous query function in the pipeline (in this cse, _fetch) then the new field is not created. 
:::

**expr**
The _field directive uses the expr keyword to create new fields by applying arithmetic operations on existing (integer) fields.

Take a look at the example given below

```
_fetch $DstPort, $EvtLen from event where $LogType=FIREWALL limit 5
>>_field $TestEL expr $EvtLen + 100
```

Here:

The _fetch directive retrieves 2 fields: $DstPort and $EvtLen (event length) for each event in the event index, where $LogType is FIREWALL. The result set is limited to the 5 latest events satisfying the where clause. The output is as shown below:

![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28115%29.png){height="" width=""}

In the pipelined query function, the _field directive creates new a field, $TestEL. This is a user defined name for a new field - test event length, as the event length field in the result set is being used for calculation (using the expr keyword). The value of $TestEL is set as the current length of an event  + 100. The output is as shown below:

![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28116%29.png){height="" width=""}

**switch_case**

The _field directive uses the switch_case keyword to create new fields by applying the switch-case logic to existing fields.

Basically, you can test an existing field (switch) for various values. Based on which value is present (case), you can assign a different value to a new field in the output. Optionally, use the default keyword, to assign a value to the new field when none of the cases are invoked. 

**Example 1**

Take a look at the example given below:

```
_fetch $EvtLen, $SrcCN from event where $LogType=FIREWALL limit 6
>>_field $TestCN switch_case $SrcCN ["IN", "BH"]: "INDIA"; ["CN"]: "CHINA"
```

Here:

The _fetch directive retrieves 2 fields: $EvtLen and $SrcCN (source country) for each event in the event index, where $LogType is FIREWALL. The result set is limited to the 6 latest events satisfying the where clause. The output is as shown below:

![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28117%29.png){height="" width=""}

In the pipelined query function, the _field directive creates new a field, $TestCN. This is a user defined name for a new field—test country, as the source country field in the result set is being tested here using the switch_case keyword. This field is populated with INDIA if the source country is IN or BH (case 1), and CHINA if the source country is CN (case 2). The field is populated with an empty string for all other values of the source country.

The output is as shown below:

![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28119%29.png){height="" width=""}

As the source country is - in the first three rows, $TestCN is an empty string.

:::(Info) (Note)
In the  above example, for an event, if the field being tested ($SrcCN) did not exist in the result set i.e. was blank (no hyphen or empty string ""), then the new field  being added will also not exist for that event. This is different from the new field that is populated wit an empty string ("").
:::

The difference is apprent when pipelining the limit directive ( for example, limit 2).  In the above example, all 3 columns including the new field will still appear in the output. This is because $TestCN exists as an empty string. If $SrcCN did not exist in the result set (even as an empty string) then applying the limit directive (limit2) will return only one field in the resultset- $EvtLen.

```
_fetch $EvtLen, $SrcCN from event where $LogType=FIREWALL limit 6
>>_field $TestCNSC switch_case $SrcCN ["IN", "BH"]: "INDIA"; ["US"]: "USA"; [“RU”]: “Russia”; default "NOT APPLICABLE"
>>_field $TestCNIT switch_case $SrcCN ["IN", "BH"]: "INDIA"; ["CN"]: "CHINA"
>>_field $EmpChk concat "b" + $TestCNIT + "a"
>>_limit 3
```

```
>>_field $TestCNSC2 switch_case $TestCNIT ["IN", "BH"]: "INDIA"; ["US"]: "USA"; [“RU”]: “Russia”; default "NOT APPLICABLE"
```

![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28120%29.png){height="" width=""}

Example 2

Take a look at the example given below:

```
_fetch $EvtLen, $SrcCN from event where $LogType=FIREWALL limit 6
>>_field $TestCN switch_case $SrcCN ["IN", "BH"]: "INDIA"; ["US"]: "USA"; [“RU”]: “Russia”; default "NOT APPLICABLE"
```

Here:

The _fetch directive retrieves 2 fields: $EvtLen and $SrcCN (source country) for each event in the event index, where $LogType is FIREWALL. The result set is limited to the 6 latest events satisfying the where clause. The output is as shown below:

![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28121%29.png){height="" width=""}

In the pipelined query function, the _field directive creates a new field, $TestCN. This is a user defined name for a new field—test country, as the source country field in the result set is being tested here using the switch_case keyword. The field is populated with INDIA (case 1) if the source country is IN or BH, with USA if the source country is US (case 2) and Russia if the source country is RU (case 3).

For all other values (keyword default), including hyphen or empty string, it is populated with NOT APPLICABLE. If the source country is not populated in the input result set (blank), then $TestCN is blank (does not exist) for that row.

![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28122%29.png){height="" width=""}

The row for which $SrcCN is blank, $TestCN is also blank. If the result set had only this row, the $SrcCN and $TestCN columns would both not exist in the result set.

**diff_hour/diff_minute/diff_day**

The _field directive can be used to create a new field indicating the difference between two timestamp fields. Using the keywords diff_hour, diff_minute, and diff_day, this difference can be expressed in hours, minutes or days, respectively, depending on the function used. 

**Take a look at the example given below:**

```
_fetch $CNAMTime, $SystemTstamp from event where $LogType=FIREWALL limit 10
>>_field $TimeDiffInHours diff_hour $SystemTstamp, $CNAMTime
```

Here:

**diff_hour/diff_minute/diff_day**

The _fetch directive retrieves 2 fields: $CNAMTime and $SystemTstamp for each event in the event index, where $LogType is FIREWALL. The result set is limited to the 10 latest events satisfying the where clause. The output is as shown below:

![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28123%29.png){height="" width=""}

In the pipelined query function, the _field directive uses the diff_hour keyword to create new a field, $TimeDiffInHours, which is the time difference between $CNAMTime and $SystemTstamp expressed in hours. The output is as shown below:

![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28124%29.png){height="" width=""}

Here, both timestamps look to be the same (differences in seconds/milliseconds). However, remember that $CNAMTime is stored in UTC (timezone) and displayed in the local timezone (here, IST). $SystemTstamp is stored and displayed as it is received in the log without any conversions. While calculating the difference, SystemTstamp is assumed to be in UTC while $CNAMTime is converted to UTC (difference between IST and UTC is 5.5 hours).

You can use the diff_minute keyword to calculate the difference in minutes. The output is as shown below (the new field is called $TimeDiffInMinutes):

![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28126%29.png){height="" width=""}

When using diff_hour small differences (seconds/milliseconds) between timestamps are ignored. These are evident when using diff_minute.

:::(Info) (Note)
When using the diff _functions(for example, diff_hour T1, T2) the differene is calculated as T1-T2 (=H).  If you swap T1and T2 ( diff_hour T2, T1) the difference will be in -H 
:::

**string**

Take a look at the example below:

```
_fetch $SrcCN, $EvtLen from event where $LogType=FIREWALL limit 3
>>_field $ProtocolUsed string http
```

Here:

The _fetch directive retrieves 2 fields: $SrcCN (source country) and $EvtLen (event length) for each event in the event index, where $LogType is FIREWALL. The result set is limited to the 3 latest events satisfying the where clause. The output is as shown below:

![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28127%29.png){height="" width=""}

In the pipelined query function, the _field directive uses the string keyword to create a new a field, $ProtocolUsed, that is set to the value specified in the query using the string keyword. The same value is populated in all rows. The output is as shown below:

![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28128%29.png){height="" width=""}

**concat**

The _field directive uses the concat keyword to create a new field that is a concatenation of existing fields and static (constant) values.
Take a look at the example given below:

```
_fetch $SrcIP, $URL from event where $LogType=WEBSERVER limit 2
>>_field $CompleteURL concat "http://" + $SrcIP + $URL
```

Here:

The _fetch directive retrieves 2 fields: $SrcIP (source IP address) and $URL for each event in the event index, where $LogType is WEBSERVER. The result set is limited to the 2 latest events satisfying the where clause. The output is as shown below:

![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28129%29.png){height="" width=""}

In the pipelined query function, the _field directive uses the concat keyword to create a new field, $CompleteURL, that is a concatenation of the string http://, the source IP address and the URL.The + operator is used for concatenation. The output is as shown below:

![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28130%29.png){height="" width=""}

**source_aton/source_ntoa**

The _field directive can be used to convert an IP address from ascii format (for example 3232238081) to network format (for example 192.168.10.1) and vice versa. This function enables better integration of DNIF with other applications that can send data in either format.

**Take a look at the example given below:**

```
_fetch $SrcIP from event where $LogType=WEBSERVER limit 1
>>_field $SourceIPAsc source_ntoa $SrcIP
```


**_field will allow you to add a new detail for JSON and List Values**

**For json value**

_fetch * from event where $Duration=5d limit 100
>>_field $Detail json {$LogType, $LogName}

The result will have one extra field with values according to the above example
"$Detail": "{'$LogType': 'FIREWALL', '$LogName': 'FORTIGATE-V5.6'}"

Here it will return with the field name and list i.e. '$LogType': 'FIREWALL', '$LogName': 'FORTIGATE-V5.6'}"


**For list value**

_fetch * from event where $Duration=5d limit 100
>>_field $Detail json [$LogType, $LogName]

The result will have one extra field with values according to the above example
"$Detail": "['FIREWALL', 'FORTIGATE-V5.6']"

Here it will return with only the list i.e. "['FIREWALL', 'FORTIGATE-V5.6']"
