## Metadata_Start
## title: _limit
## original-url : https://docs.dnif.it/v91/docs/limit
## Metadata_End
_limit is a query directive used to limit the number of rows in a result set to the integer value specified in the query function. _limit always picks (includes) rows from the top of the result set of the previous query function in the pipeline.

**Syntax**

The generic syntax of the _limit directive is as given below: 

```
_limit <integer>
```

Example

Take a look at the example given below:

```
_fetch * from event where $LogType=FIREWALL group count_unique $SrcIP limit 100
>>_limit 7
```

Here:

The _fetch directive retrieves all fields for each event in the event index where $LogType is FIREWALL. The result set is grouped by unique values of $SrcIP along with a count (count_unique) for each group. The result set is sorted in the descending order of count_unique (by default). It is then limited to 100 rows. The output is as shown below:

![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%2867%29.png){height="" width=""}

In the pipelined query function, the _limit directive limits the result set to the first 7 rows (from the top of the result set). The output is as shown below:

![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%2868%29.png){height="" width=""}
