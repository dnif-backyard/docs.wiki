## Metadata_Start
## title: _sort
## original-url : https://docs.dnif.it/v91/docs/sort
## Metadata_End
_sort is a query directive used to sort the result set.

**Syntax**

The generic syntax of the _sort directive is as given below:

```
_sort by <$Field> [ ASC | DESC ]
```

Here,
* $Field is the field based on which the result set is sorted.
* ASC | DESC indicates the order of sorting (ascending or descending).

Example
Take a look at the example given below:

Here:
```
_fetch * from event where $LogType=WEBSERVER group count_unique $SrcIP limit 10
>>_sort by count_unique ASC
```

The _fetch directive retrieves all fields for each event where $LogType is WEBSERVER. The result set is grouped by unique values of $SrcIP along with their individual row count.

The result set is sorted in the descending order of count_unique (by default). It is then limited to 10 rows. The output is as shown below:

![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%2862%29.png){height="" width=""}

In the pipelined query function, the _sort directive reorders the result set in the ascending order of count_uniqueusing the ASC keyword. The output is as shown below:

![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%2863%29.png){height="" width=""}

:::(Info) (Note)
You can also sort an alphanumeric field in ascending (a to z) or descending (z to a) order.
:::

