## Metadata_Start
## title: _agg
## original-url : https://docs.dnif.it/v91/docs/agg
## Metadata_End
The _agg query directive is used to perform aggregations on the result set.

Example: A quick example is given below:

```
_fetch * from event where $LogID=60 limit 5
_agg count
```

Here:
1. The _fetch directive retrieves all fields for each event in the event index where $LogID is 60. We limit the result set to the 5 latest events satisfying the where clause. The output is as shown below:

![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%2852%29.png){height="" width=""}

2. In the pipelined query function, the _agg directive uses the count keyword to count the rows in the result set returned by _fetch.

![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%2854%29.png){height="" width=""}

The _agg query directive lets you:

* Count rows in a result set
* Group rows in a result set and perform arithmetic operations (on a field) in each group
* Group rows in a result set and count the rows in each group
* Perform arithmetic operations on a field in the entire result set


**SYNTAX**
The generic syntax of the _agg directive is as given below:

```
_agg [function] [$field1, $field2]
function:
count_unique | stat_unique | count | [sum|min|max|avg] [compute field]
stat_unique [$field1, $field2] [sum|min|max|avg] [compute field]
count_unique $field1, $field2…,$field4
count
```

Here:

* stat_unique: It performs the sum|min|max|avg operations in each group on the compute field specified in the query. The keywords stand for summation, minimum value, maximum value and average, respectively, of the specified compute field in each group.
* count_unique: It counts the rows in each group.
* count: It counts rows in the entire result set.
* sum/min/max/avg: It gives the summation, minimum value, maximum value and average respectively of the specified compute field in the entire result set.


## Stat Unique

The _agg directive uses the stat_unique keyword to perform an aggregation (grouping) on one or more specified fields and give a statistic for each group. These statistics include min, max, sum and avg.

EXAMPLE 1
Take a look at the example given below:

```
_fetch * from event where $LogID=60 limit 100
>>_agg stat_unique $DstPort max $EvtLen
```

Here:
1. The _fetch directive retrieves all fields for each event in the event index where $LogID is 60. We limit the result set to the 100 latest events that satisfy the where clause. The output is as shown below:

![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%2855%29.png){height="" width=""}

:::(Info) (Note)
The outputs shown in the screenshot may only be partial outputs in many cases.
:::

2. In the pipelined query function, the _agg directive uses the stat_unique keyword to aggregate and group unique $DstPort (destination port) values and give the maximum $EvtLen (event length) for each group (using the keyword max). The output is as shown below:

![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%2857%29.png){height="" width=""}

In the result set returned by the _fetch query function, amongst all rows (events) with the destination port 10554, the maximum value of event length was 162. This is highlighted in the image above.

:::(Info) (Note)
* You can use the keywords min, sum or average (instead of max) to calculate the minimum value, summation or average respectively of a group.
* The number of events fetched by the _fetch directive is limited to the duration specified in the Date Selector  on the Search GUI. By default, the duration is the last 24 hours.
:::

EXAMPLE 2
We can also form groups using more than one field. Take a look at the example given below:

```
_fetch $LogID, $SrcIP, $DstPort, $EvtLen from event where $LogID=60 limit 100
>>_agg stat_unique $SrcIP, $DstPort max $EvtLen
```

Here:
1. The _fetch directive retrieves the $LogID, $SrcIP, $DstPort, and $EvtLen fields for each event in the event index where $LogID is 60. We limit the result set to the 100 latest events satisfying the where clause. The output is as shown below:

![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%2858%29.png){height="" width=""}

2. In the pipelined query function, the _agg directive uses the stat_unique keyword to aggregate combinations of the $SrcIP (source IP) and $DstPort (destination port) values and give the maximum $EvtLen (event length) for each group using the keyword max. The output is as shown below:

![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%2861%29.png){height="" width=""}

The destination port 1433 has events from (at least) two source IP addresses (highlighted in the image above). The events in the first combination group of destination port and source IP are such that the maximum length is 162. Similarly, for the second combination group, the maximum event length is 163.
