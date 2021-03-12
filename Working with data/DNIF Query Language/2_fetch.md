## Metadata_Start
## title: _fetch
## original-url : https://docs.dnif.it/v91/docs/fetch
## Metadata_End
_fetch is a query directive used to retrieve data from your datanode. It lets you filter, group, label, and limit your search results. You can also write multiple fetch query functions in a pipeline to create an inclusive result set which includes results of all these fetch query functions. _fetch is the only query directive that is designed to directly query the datanode.

Example:
A quick example is given below:
```
_fetch * from event where $Stream=NETWORK-FIREWALL AND $Duration=1M limit 10
```

This query retrieves all fields for each event where $Stream is NETWORK-FIREWALL.

![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28473%29.png){height="" width=""}

The _fetch directive allows you to:

* choose the different query logs stored in datanode
* filter data using text pattern matching using wildcard and regex.
* group data and perform certain operations on each group,
* label data for further logical operations

## Syntax
The generic syntax of the _fetch directive is as given below:

```
_fetch [*] 
from [ event] 
where [$Stream=value] [AND | NOT] field2=value*
group [ [sum | min | max | avg] $field] | [ count_unique $field1, $field2,...$field4 ] | [count]| [timeslice <integer>[m|d|h|M] ]
as #labelname
limit <integer> | first <integer> | last <integer>
```

Here:

* from: Lets you choose the stream to query.
* where: Lets you filter rows in a result set.
* group: Lets you perform aggregation on the result set to calculate sum, max, min, and avg of a specified field in the entire result set. You can also group unique values of a specified field and count events in each of these groups. Lastly, you can group (bucket) events based on time (timeslice).
* as: Lets you assign a single label to events in a result set retrieved by a query function.
* limit | first | last: Lets you limit the rows in a result set and choose whether to display it in default or reverse order.

## Field Selection
The _fetch directive can be used to include only certain fields in a result set by mentioning the list of field names separated by a comma immediately after the _fetch keyword.

Take a look at the example given below: 
```
_fetch $DevSrcIP, $LogEvent, $CNAMTime from event limit 10
```
As seen in the image below, this query retrieves three fields: $DevSrcIP, $LogEvent and $CNAMTime for each event in the event index. The result set is limited to the 10 latest events.

The output is as shown below
![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%286%29.png){height="" width=""}


:::(Info) (Note)
The outputs shown as screenshots may only be partial.
:::



To retrieve all available fields, use * (asterisk) instead of the fields list in the query.

The number of events fetched by the _fetch directive is limited by the duration specified in the Date Selector  on the Search page. Only events whose $CNAMTime falls within this duration are retrieved by the fetch query. By default, the duration is the last five minutes. The date selector uses your local timezone. $CNAMTime is internally stored in UTC (time standard). In a fetch query, it is displayed in your local timezone as configured in the console (after conversion). The console allows you to normalize time zones across deployments.

![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%289%29.png){height="" width=""}

This query retrieves all the fields, for each event, in the event index. The result set is limited to the 100 latest events.

### Where Clause

The where clause filters data returned by the query based on the conditions you specify immediately after the where keyword. Hence, you can use this clause to search for events based on the values of one or more fields in various permutations as desired.

Take a look at the example given below:

```
_fetch $CNAMTime, $LogEvent, $LogType from event where $LogType=FIREWALL limit 4
```

This query retrieves 3 fields: $CNAMTime, $LogEvent, and $LogType, for each event in the event index, where $LogType is FIREWALL. The result set is limited to the 4 latest events satisfying the where clause. The output is as shown below.

![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%2812%29.png){height="" width=""}

:::(Info) (Note)
The search is case-sensitive. FIREWALL is not the same as firewall .
:::


**IN Operator**

The IN operator will allow you to specify values in a WHERE clause as follows. 

1. To specify the where clause further by giving a list

Example:_fetch * from event where $Duration=1d AND $PStatus in [PAD, PER] limit 100

(Here it will return only those logs where the $PStatus matches any of the values in the given list i.e. PAD,PER).

2. To choose the where clause variable from the result of first fetch

Example: 
_fetch $MaliciousIP, $Engine from maliciousDB_evt_store where $Duration=1d limit 100
>>_fetch * from event where $Duration=1d AND $SrcIP in [_MaliciousIP_] limit 10

Here it will return only those logs where the $SrcIP matches any of the values in the specified variable received from the first fetch i.e. [_MaliciousIP_]

## Duration

This option lets you specify the start and end timestamp for retrieving events from the datanode. On the Search page, by default, we have a duration of five minutes (based on the time you opened the search page) which can be modified using the GUI. However, this can be overridden using the two options below:

**EXAMPLE 1**
Take a look at the example given below:

```
_fetch * from usage where $Duration=2d first 10
```
This query retrieves all fields for each event in the usage index which have been created between Now=2 days and Now ($Duration is 2 days) where Now refers to the time of executing the query. The result set is sorted in the ascending order of $CNAMTime (oldest/earliest event first) using the first keyword. (The first keyword in explained in detail later on in this article.) The integer value after the first keyword is used to limit the number of rows in the result set. We discuss the first keyword in detail later in this article. The output is as shown below:

![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%2835%29.png){height="" width=""}

This query was executed at 5:10pm on 28th June, 2018. This is the end time while 5:10pm on 26th June, 2018 is the start time of our duration. As we use the first keyword, we see the rows for 26th June (oldest first) in the above image.

**EXAMPLE 2:**
Take a look at the example given below:

```
_fetch * from event where $StartTime=2018-06-25T16:42:15 AND $EndTime=2018-06-26T12:36:19 limit 3
```


This query retrieves all fields for each event in the event index which have been received by DNIF between the $StartTime (start time) and $EndTime (end time) specified in the query. The result set is limited to the 10 latest (newest) events (in that duration) satisfying the where clause. The output is as shown below:

![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%2836%29.png){height="" width=""}

Example 3:

_fetch query directive includes @now in starttime and endtime. @now will consider the current time of the server while the query is being executed.

Example: 
```
_fetch * from event where $StartTime=@now-3h and $EndTime=@now-1h limit 10
```

## Group Clause

Group clause enables you to aggregate data within the result set

The group clause consist :

* Arithmetic Aggregate
* Count Aggregate
* Time Slice
* Group count

:::(Info) (Note)

* The group clause works like the _agg query directive. However, while the group clause performs the aggregation natively on the datanode, the _agg directive performs the aggregation on the result set of a previous query function in the pipeline.
* You can use **group count** function, that returns the total number of events in that specified duration. 
:::

### Arithmetic Aggregate
Lets you perform simple arithmetic functions on a specified field in the entire result set.

The group clause in the _fetch directive lets you perform simple arithmetic functions on a specified field in the entire result set. These operations include sum, min, max and avg. Take a look at the example given below:

```
_fetch * from event where $Duration=24h group sum $EvtLen limit 10
```

This query retrieves all fields for each event in the event index which have been received (stored) in the last 24 hours. The result set is then grouped by the sum of values of $EvtLen (event length). The output is as shown below:

![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%2837%29.png){height="" width=""}

:::(Info) (Note)
The limit clause has no significance here. It does NOT mean that a summation of event length of only the last 10 events received is displayed. The sum displayed is the summation of event lengths of all events received in the lLets you count unique occurrences of values of a specified field (or a combination of fields) in the result setast 24 hours. The output would always have one row. However it is mandatory to include a limiting clause as per the generic syntax of the _fetch directive.
:::

### Count Aggregate
Lets you count unique occurrences of values of a specified field (or a combination of fields) in the result set

The group clause in the _fetch directive also lets you count unique occurrences of values of a specified field (or a combination of fields) in the result set. It groups rows based on unique values of a specified field (or combination of fields) and displays the count of each group. This is done using the count_unique keyword.

**EXAMPLE 1:**
Take a look at the example given below:

```
_fetch * from event where $LogType=WEBSERVER group count_unique $URL limit 5
```
This query retrieves all fields for each event in the event index where $LogType is WEBSERVER. The result set is grouped by unique URLs present in it along with their individual row count (count_unique). The result set is sorted in descending order of count_unique (by default). It is then limited to 5 rows. The output is as shown below:

![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%2839%29.png){height="" width=""}

As shown, the highlighted URL has been referenced 879 times.

:::(Info) (Note)
The result set of a count_unique function will always be sorted in descending order based on the values in count_unique field.
:::

**EXAMPLE 2:**
Take a look at the example given below:

```
_fetch * from event where $Stream=NETWORK-FIREWALL group count_unique $SrcIP,$SrcPort limit 3

```

This query retrieves all the fields for each event where $Stream is NETWORK-FIREWALL. The result set is grouped by unique combinations of $SrcIP and $EvtLen present in it along with their individual row count (count_unique). The output is as shown below:

![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28472%29.png){height="" width=""}

The above screenshot displays, 3 unique $SrcIP, $SrcPort have been included and for each of these, 3 unique events lengths have been included.

You can compare this with the output of the previous example.

:::(Info) (Note)
Based on the value of limit (for example limit N ), a maximum of N x N rows will be present in the output. In the above example (limit 3), if the first URL (Here /) had only 2 unique event lengths, there would have been only 8 rows in the result set.

DQL supports upto four levels of aggregations as shown below:
group count_unique $SrcCN, $SrcISP, $DstIP, $User . Here, $User will be aggregated by $DstIP which will further be aggregated into $SrcISP and $SrcCN.
:::

Example 3:

For _fetch group function aggregation limit can be set to zero

For DQL Queries with group function,  you can apply an aggregate with the limit clause set as zero. This will display all the available records as the limit is zero.
Example:
__fetch * from event where $LogID=60 group count limit 0

Here, The _fetch directive retrieves all fields for each event in the event index where $LogID is 60.

Example 4: Query to fetch details using Group Count function

```
_fetch * from event where $Duration=5m AND $Stream=OTHER group count limit 1
```

![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28781%29.png){height="" width=""}

Here, The _fetch directive retrieves total number of events in that specified duration.

### Timeslice

Gives a count of events in each bucket (time interval)

#### USING $CNAMTIME

The timeslice keyword groups events based on the time they were stored in DNIF. It also gives a count of events in each bucket (time interval). It is widely used in queries written to create charts (for example, line charts and bar charts) which involve timelines/time intervals. By default, the timeslice function creates these time intervals using the $CNAMTime field. The duration (length) of these time intervals is specified along with the timeslice keyword.

:::(Info) (Note)
$CNAMTime is the time (timestamp) when an event was received and stored by DNIF.
:::


Take a look at the example given below:

```
_fetch * from event where $LogType=WEBSERVER group timeslice 1h limit 1000
```

This query retrieves all fields for each event in the event index where $LogType is WEBSERVER. The result set is grouped into buckets of 1 hour intervals on $CNAMTime along with the count for each interval. By default, the result set is sorted such that the oldest (earliest) time interval appears first. The output is as shown below:

![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%2841%29.png){height="" width=""}

The Date Selector on the Search page is set at its default value of five minutes. Hence, this query picks events in the last five minutes. 

:::(Info) (Note)
The limit keyword has no significance here. The number of output rows are not dependant on it. However it is mandatory to include a limiting clause as per the generic syntax of the _fetch directive.

Along with the timeslice keyword, use ‘m’ for minute and ‘h’ for hour.
:::

Example: Use timeslice 1h to create intervals of 1 hour each. Use timeslice 1m to create intervals of 1 minute each. 


:::(Info) (Note)
The starting point of the time intervals (hh:15 or hh:30 and so on) are based on the value (interval length) specified along with the timeslice keyword. Also, if any row (time interval) is missing in the result set, it means that no events were received during that time interval.
:::

As you see the timeslice keyword is followed by 1h which means one hour, you could also use ‘m’ for minute.


## Labelling

Lets you add (assign) a label to events in the result set using the as keyword

Labelling lets you add (assign) a label to events in the result set using the as keyword. The same label would be assigned to all events retrieved by one fetch query function. When executing several fetch query functions in one pipeline, a label (for example, A) can be added to the events fetched by the first fetch query function while a different label (for example B) can be added to the result set of the next fetch query function. These assigned labels can be used in subsequent query functions using the _checkif or _agg directive to write more complex queries in a simple manner.

Take a look at the example given below:

```
_fetch * from event as #A limit 5
>> _fetch * from event where $DstIP=202.XX.XX.247 as #B limit 5
>>_agg count_unique $Label
```


Here:
1. Here: The fetch query function (f1) retrieves all fields for each event in the event index and adds a field $Label with the value #A (in the result set) for each of the rows. As we limit the result set to the 5 latest events, these labels are assigned to only the 5 events fetched. The output is as shown below:

![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%2843%29.png){height="" width=""}

The labels and destination IP addresses for these five events are as shown below:

![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%2844%29.png){height="" width=""}

A label #A has been added to these 5 events.

2. In the pipelined query function (f2), the _fetch directive retrieves all fields for each event in the event index where $DstIP (destination IP) is as specified in the query function and adds a field $Label with the value #B (in the result set) for each of the rows. As we limit the result set to the latest 5 events satisfying the where clause, these labels are assigned to only the 5 events fetched. The output is as shown below:

![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%2845%29.png){height="" width=""}

The destination port and labels after the second query function are as shown below:

![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%2846%29.png){height="" width=""}

A label #B has been added to the five events having destination IP as 202.XX.XX.247

3. In the pipelined query function (f3), the _agg directive using the count_unique keyword, groups events in the result set based on $Label and gives the count of each. The output is as shown below:

![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%2847%29.png){height="" width=""}

:::(Info) (Note)
When using labels in a fetch query function, the _fetch directive defaults to a _fetch *. Even if you specify certain field names, instead of the asterisk, it would still retrieve all the fields.
:::

## Limit and Choosing

limit is used for limiting the number of rows in the result set of a fetch query function. It is a mandatory clause. It also decides which rows (oldest or newest) are chosen to be a part of the final result set.

:::(Info) (Note)
By default, _fetch sorts the result set in the descending order of $CNAMTime i.e. latest/newest events first. Limiting happens on this result set.

Every _fetch query function should have one of the three keywords: limit/first/last .
:::

The limit keyword picks the newest or latest events to be a part of the result set. Hence, the latest/newest events appear first in the result set. The result set is then limited to the number of rows specified in the query after the limitkeyword.

Take a look at the example given below:

```
_fetch $CNAMTime, $LogEvent, $DstPort from event where $DstPort=23 limit 2
```

This query retrieves three fields: $CNAMTime, $LogEvent and $DstPort for each event in the event index where $DstPort is 23. However, we limit the result set (limit 2) to only 2 latest events which satisfy the where condition. The result set is sorted in the descending order of $CNAMTime (new events first). The output is as shown below:

![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%2849%29.png){height="" width=""}

The search page was opened and query executed at 6:30 pm on 28th June, 2018.

:::(Info) (Note)
The limit keyword is to be understood in context to the query. For example, if a fetch query function (on the event index) uses aggregation ( group keyword) along withcount_unique , the result set does not contain events. Instead, it contains groups and counts for each group. The result set is first sorted in the descending order of counts (count_unique ) and then limit is applied to limit the number of rows in the result set.
:::

### FIRST

The first keyword picks the oldest or earliest events to be a part of the result set. Hence, the oldest/earliest events appear first in the result set. The result set is then limited to the number of events specified in the query after the first keyword.

Take a look at the example given below:

```
_fetch $CNAMTime, $LogEvent, $DstPort from event where $DstPort=23 first 2
```

Here, remember that the Date Selector on the Search page has been set to 24 hours. This query retrieves three fields: $CNAMTime, $LogEvent and $DstPort for each event in the event index where $DstPort is 23. However, we limit the result set (first 2) to only 2 oldest events which satisfy the where condition. The result set is sorted in the ascending order of $CNAMTime (oldest events first). The output is as shown below:

![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%2850%29.png){height="" width=""}

The search window was opened and query executed at 6:30 pm on 28th June, 2018. Notice that the events displayed in the image above were received on 27th June, 2018. These are the oldest two events satisfying the where clause. Also notice that the oldest event has appeared first in the result set.

### LAST
This works in similar to the limit keyword. This is because the the last keyword also picks the newest/latest events first and then limits the number of events to be included in the final result set.

Take a look at the example given below:

```
_fetch $CNAMTime, $LogEvent, $DstPort from event where $DstPort=23 last 2
```
The output is as shown below:

![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%2851%29.png){height="" width=""}

The search page was opened and query executed at 9:23 am on 28th June, 2018.

:::(Info) (Note)
Do not use the first or last keywords along with the group clause.
:::


