## Metadata_Start
## title: _lookup
## original-url : https://docs.dnif.it/v91/docs/lookup
## Metadata_End
_lookup is a query directive used to make API calls to third party databases.

Security analysts may want to dig deep and retrieve additional details of an IP address, domain, file, URL and so on. For this, several third parties (providers) continuously analyze these elements, and maintain databases of (security) information. These databases can be accessed via API calls. The _lookup directive allows you to integrate DNIF with these providers using plugins. Plugins, whose functions can be called using the _lookup directive, are called lookup plugins.

The _lookup directive calls specific functions, present in these plugins, that make API calls to third parties to retrieve security information about the parameters passed in the functions.

:::(Info) (Note)
Only lookup plugins can be used  with the  _lookup directive.  Lookup plugins are prefixed with lookup-. They must be downloaded/cloned and configured before they can be used in the lookup query functions.
:::

**Syntax**

```
_lookup <lookup_plugin_name> <function_name> parameter1, parameter2, ....
```

Here,

* <lookup_plugin_name>: Name of the plugin being used
* <function_name>: Name of the plugin function being

:::(Info) (Note)
Note: The examples below use the Virustotal lookup plugin. This plugin has been already downloaded and configured for use.
:::

Example 1
Take a look at the example given below:
```
_fetch $SrcIP from event limit 1
>>_lookup virustotal get_ip_report $SrcIP
```

Here:

The _fetch directive retrieves $SrcIP (source IP address) for each event in the event index. The result set is limited to the latest event. The output is as shown below

![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28132%29.png){height="" width=""}

In the pipelined query function, the _lookup directive calls the get_ip_report function of the VirusTotal plugin. $SrcIP is passed as a parameter to the function. This function makes an API call to VirusTotal to get a report of this source IP address. This report  contains details about the IP address such as the latest URL hosted on it, domain resolved to it, country to which it belongs and so on. This report can be used for cross-validation or further analysis. The output is as shown below:  

![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28133%29.png){height="" width=""}

:::(Info) (Note)
In general, each plugin has various functions which can be called using the _lookup directive. Details about these different functions, including their purpose, syntax and output fields can be obtained.
:::

Example 2
Take a look at the example given below:

```
_fetch $Filehash from vttest limit 2
>>_lookup virustotal get_filehash_report $Filehash
```

Here:

The _fetch directive retrieves the $Filehash field for each event (row) in the vttest (custom) index. The result set is limited to the two latest events. The output is as shown below:

![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28134%29.png){height="" width=""}

In the pipelined query function, the _lookup directive calls the get_filehash_report function of the VirusTotal plugin. $Filehash is passed as a parameter to the function. This function makes an API call to VirusTotal to get a report of this file using its hash value. This report contains several details about the file including the number of sources that have reported this file as malicious and the names of these sources. This report can be used for cross-validation or further analysis. The output is as shown below:  

![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28135%29.png){height="" width=""}

As seen in the output image above, the two file hashes have been reported as malicious by 41 and 56 sources respectively, as shown in the $VTPositives field. The $VTPositives field contains details about the sources/providers. For this field, any value greater than 5 is an indication that the hash is of a malicious file.

:::(Info) (Note)
For the details each field in the above output, refer to the readme section on  https://github.com/dnif/lookup-virustotal page of the VirusTotal lookup plugin.

Also, the vttest index is a custom event store created to demonstratee this example. It dose not exist in DNIF by default. However, it can be created/imported. 
:::
