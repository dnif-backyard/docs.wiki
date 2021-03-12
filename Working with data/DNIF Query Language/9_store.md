## Metadata_Start
## title: _store
## original-url : https://docs.dnif.it/v91/docs/store
## Metadata_End
The _store directive is used to write and store the result set, permanently on the hard disk, for later use.

**Syntax**
```
_store in_disk <eventstore_name> [ stack_replace | stack_append | key_replace ]
```

Here:

* in_disk: Stores the result set on hard disk (permanent storage)
* stack_replace: Replaces the complete event store or creates a new event store
* stack_append: Appends fetched values to a pre-existing event store
* key_replace: Replaces all values of a pre-existing key/column in a event store with new values

:::(Info) (Note)
The result set stored using the _store directive is referred as an event store. 
:::

## Event Store type

### in_disk

With the in_disk keyword, you can write a result set to a permanent event store on the DNIF container’s Hard Disk Drive [HDD]. This data will remain available unconditionally to the container or host machine even after restart.

:::(Info) (Note)
Specifying the in_disk keyword is mandatory.  In future, new options addition to  in_disk would be added.
:::

Take a look at the example given below:

```
_fetch * from event where $Duration=12h group count_unique $Action limit 5
>>_store in_disk test_ibruk_action_list stack_replace
```

Here:

![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%2874%29.png){height="" width=""}

The _fetch directive retrieves all fields for each event in the event index that have been (received and) stored in the last 12 hours ($Duration=12h). The result set is grouped by unique values of $Action along with a count (count_unique) for each. The result set is sorted in the descending order of count_unique (by default). It is then limited to 5 rows. The output is as shown below:

In the pipelined query function, the _store directive stores the result in the DNIF hard disk drive (in_disk) with the event store name test_ibruk_action_list. The output is as shown below:

![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%2875%29.png){height="" width=""}

The _store directive acts as a pass through. It does not modify the result set returned by the previous (in this case, the _fetch) query function. Hence both result sets above, are identical.

:::(Info) (Note)
stack_replace is explained in later  in this article.
you can retrieve the data stored in event store using _retrieve directive
:::

Stack writing instruction or event store writing instruction refers to the way the result set is written on the storage. You can either replace all the previous rows with new rows (stack_replace), append new rows after the existing rows (stack_append) or specify which rows to update and which ones to add afresh (key_replace).

## Stack writing instruction
:::(Info) (Note)
In this context, stack refers to the stored result set. 
:::

### stack_replace

This writing instruction is commonly used when creating a new event store. Running the stack_replace instruction on an existing event store will replace the existing data in the event store with new data.

**Take a look at the example given below:**

```
_fetch * from event where $Duration=2h AND $LogType=WEBSERVER group count_unique $SrcIP limit 3
>> _store in_disk test_ibruk_store_ipcount stack_replace
```

Here:

The _fetch directive retrieves all fields for each event in the event index that have been (received and) stored in the last 2 hours ($Duration=2h) and have $LogType as WEBSERVER. The result set is grouped by unique values of $SrcIP along with a count (count_unique) for each. The result set is sorted in the descending order of count_unique (by default). It is then limited to 3 rows.

The output is as shown below:

![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%2876%29.png){height="" width=""}

In the pipelined query function, the _store directive stores the result in the DNIF hard disk drive (in_disk) with the event store name test_ibruk_store_ipcount.

As the _store query function acts as a pass through, it does not modify the result set of the earlier query function (in this case _fetch). The output is as shown below:

![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%2877%29.png){height="" width=""}

In the last hour, there were events from three unique IP addresses.Since we use the stack_replace keyword, the previous contents of the event store (if any) are erased and new content is added to it.

In the case of this example, since the event store does not exist, a new one was created.
 
 To view the event store, we use the _retrieve directive as shown below:
 
```
_retrieve test_ibruk_store_ipcount
```

![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%2878%29.png){height="" width=""}

As shown in the image, the result of the _store query function is stored in the event store test_ibruk_store_ipcount. As this event store has been newly created, it does not have any older information.

### key_replace

Here, key(s) refers to the values of the field specified in the query while value(s) refers to the corresponding values of the other field. One Key and its corresponding Value make a key-value pair as shown below:

![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%2879%29.png){height="" width=""}

The key_replace instruction is useful when there is a need to update the data stored for certain pre-existing keys with the latest values. For new keys, this instruction will automatically append the key-value pair to the event store.

The example below is a continuation of the earlier example used in stack_replace:

```
_fetch * from event where $Duration=3h AND $LogType=WEBSERVER group count_unique $SrcIP limit 5
>> _store in_disk test_ibruk_store_ipcount key_replace $SrcIP
```

Here:

The _fetch directive gives a similar result as the one in the stack_replace example. The only difference is the $Duration. In this example, we fetch events received and stored in the last 3 hours. The output is as shown below:

![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%2880%29.png){height="" width=""}

In the pipelined query function, the _store directive stores the result in the DNIF hard disk drive (in_disk) in the existing event store test_ibruk_store_ipcount using the stack_replace option.

As the _store query directive acts as a pass through, it does not modify the result set of the earlier query function (in this case _fetch). The output is as shown below:

![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%2881%29.png){height="" width=""}

In the last 5 hours there were events from five unique IP addresses. The first three are the same as the earlier example. However, their counts are different.

The key_replace keyword modifies the existing test_ibruk_store_ipcount event store. Here $SrcIP is the key column. The _store directive modifies the value (count_unique) of the key for those keys (values of $SrcIP) that exist in the event store. New $SrcIP(s) (keys) and corresponding count_unique (values) are appended to the event store.

```
_retrieve test_ibruk_store_ipcount
```

![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%2882%29.png){height="" width=""}

To view the event store, we use the _retrieve directive as shown below:

As shown, the $SrcIP(s) (keys) for which count_unique (value) has changed (from our earlier example) now have updated counts. In this example, it is the first 3 IP addresses. These $SrcIP(s) (in the first 3 rows) are pre-existing keys. Hence, as these three IP addresses are already present in the event store, they are not added to the event store again. Only their counts (count_unique) i.e the values have been updated. For new keys (the last 2 rows), the key-value pairs ($SrcIP-count_unique) are appended at the end of the event store.

### stack_append

The stack_append instruction appends the fetched result at the bottom of the event store. Unlike key_replace or stack_replace, this instruction can only append and will not replace any of the existing data. Also, there is no concept of key-value pairs in this case. All records are simply appended at the end of the event store, without any comparisons with existing data.

The example below is a continuation of the earlier example used in key_replace:

```
_fetch * from event where $Duration=90m AND $LogType=WEBSERVER group count_unique $SrcIP limit 2
>> _store in_disk test_ibruk_store_ipcount stack_append
```

Here:

The _fetch directive gives a similar result as the one in the key_replace example. The only difference is the $Duration. In this example, we fetch events received and stored in the last 90 minutes. The output is as shown below:

![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%2883%29.png){height="" width=""}

In the pipelined query function, the _store directive stores the result in the DNIF hard disk drive (in_disk) in the existing event store test_ibruk_store_ipcount using the stack_append option.

![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%2884%29.png){height="" width=""}

As shown, there are events from two unique IP addresses in the last 3 hours.

In this case, when we use the stack_append keyword, pre-existing data will not be updated. These records will be treated as new records and will be appended at the bottom of the event store.

As the _store query directive acts as a pass through, it does not modify the result set of the earlier query function (in this case, the one with _fetch). The output is as shown below:

To view the event store, we use the _retrieve directive as shown:

As the _store query directive acts as a pass through, it does not modify the result set of the earlier query function (in this case, the one with _fetch). The output is as shown below:

```
_retrieve test_ibruk_store_ipcount
```

![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%2885%29.png){height="" width=""}

As shown, the last two records (highlighted in red) are added to the event store afresh.

### Keys with multiple columns as Value

You can specify only one Key column with key_replace. If there are multiple columns for a single Key value (for example, xxx.xxx.xx.250), all columns apart from Key, represent a single combined Value for that Key. A change in Value could mean a change (addition or deletion) of columns.

![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%2886%29.png){height="" width=""}

Here, $SrcIP (source IP address) is the Key column.

The first row has a source IP address xxx.xxx.xx.250 (Key) and a count_unique of 1156 (Value).

The second row has an source IP address xxx.xxx.xxx.126 (Key) but its Value is a combination of two columns $AddrScheme (STATIC) and $DevSrcIP (xxx.xx.xx.153).

If the same Key (xxx.xxx.xxx.126) is updated with a Value of:

* $AddrScheme=DYNAMIC and $DevSrcIP = xxx.xx.xx.160 then both the columns are updated.
* $AddrScheme=DYNAMIC only (and no $DevSrcIP column in the result set), then the $AddrScheme column is updated while the $DevSrcIP column would be blank. If the first row did not exist in our event store, then after this update the $DevSrcIP column would not be present in the event store.

### Non-Unique Keys

If a Key column has repeated values (two Keys are same), then only the first of the two rows are replaced with updated Value columns.

![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%2887%29.png){height="" width=""}

Here $SrcIP is the Key column and the two rows highlighted have the same source IP address.

We update the event store using key_replace ($SrcIP as the key) with the result set shown below:

![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%2888%29.png){height="" width=""}

Only the first of the two rows in the result set have updated Value columns as shown below:

![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%2889%29.png){height="" width=""}
