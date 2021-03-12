## Metadata_Start
## title: Investigate an EPS Spike Review
## original-url : https://docs.dnif.it/v91/docs/investigate-an-eps-spike-1
## Metadata_End
## Overview
Events Per Second (EPS) is the rate at which the events are transmitted to the DNIF Adapter every second. An uncontrolled spike in the EPS may overwhelm the available infrastructure and introduce delay or failure of the data processing pipeline.

## How it happens

Systems are sized and engineered to handle a certain amount of load, going overboard for long durations can overwhelm the processing system. An EPS spike needs to be detected quickly and the root cause identified and handled to ensure there is no impact on operations.

EPS spike can be caused because of the following two reasons

* New set of devices have been added to transmit events to DNIF 
* An existing device is generating above normal events

## **Investigate an EPS Spike**

To investigate an EPS Spike, execute the following query:
```
_fetch * from event where $Duration=24h group count_unique $EventID limit 10
```

Sample output:
```
_fetch it from event where $Duration=lh group count_unique $EventID limit 100

$EventID              count_unique                                                                                             
5156                  1435143                                                                                
1221                  4798                                                                                           
2413                  1662                   	
200                   1394
```
The sample output shows a list of the events generating excessive, and unusual, traffic. Based on the output generated suppress the required event to control the traffic and the consequent spike in the EPS.

## **Discoveries and Resolutions**

The query output will help you to determine the event(s) responsible  for EPS Spike. Organizations can allow or restrict event suppression in case of an EPS Spike. 

DNIF, recommends the following:

* NXLog Events Suppression (if allowed)
* PICO - Filter Events
* Check Hardware Availability (if suppression not allowed)

### NXLog Events Suppression -- this should be another document

Events Suppression process will discard all the events generated from the particular event id responsible for EPS spike. Thereby, increasing the performance rate at which the events are transmitted to DNIF.

To suppress the events, update the required Event ID in the following file:


```
#============ Define ROOT here =================== 
#define ROOT C:\Program Files\nxlog
define ROOT C:\Program Files (x86)\nxlog 
#============ NXLog Machine Log info ============= 
Moduledir %ROOT%\modules
CacheDir %ROOT%\data
Pidfile %ROOT%\data\nxlog.pid 
SpoolDir %ROOT%\data
LogFile %ROOT%\data\nxlog.log

#=========== For Windows Event Log =========== 
<Extension json>
Module xm_json
</Extension>

<Input MSEvtIN>
# For windows 2003 and earlier use the following: 
#Module im_mseventlog
# Else, use following:

Module im_msvistalog
Query   <QueryList>\
	<Query Id="0">\
	<Select Path="Application">*</Select>\
	<Select Path="Security">*</Select>\
	<Select Path="System">*</Select>\
	<Select Path="Setup">*</Select>\
<Suppress Path="Security">*[System[(EventID=5156)]]</Suppress>\
	</Query>\
	</QueryList>
</Input>

<Output MSEvtOUT> 
Module om_udp 
Host 192.168.15.62
Exec $EventReceivedTime = integer($EventReceivedTime) / 1000000; \
	to_json();
</Output>

<Route 1>
Path MSEvtIN => MSEvtOUT 
</Route>
```
In the above sample file <Suppress Path="Security">*[System[(EventID=5156)]], denotes that the event ID 5156 from the System folder is being suppressed.
    
### PICO - Filter Events
    
PICO, a DNIF component used to collect, filter, buffer and forward logs. PC is a solution best used in remote sites, where events are transferred over a remote link to a central DNIF deployment. Ideally suited for remote site, multi-site deployments or MSS environments. With PICO you can efficiently throttle events in case the queue exceeds the threshold limit or the server performance is low. 
 
 For more information on PICO, refer [https://docs.dnif.it/admin-guide/v/v8.7.1/components/pico](https://docs.dnif.it/admin-guide/v/v8.7.1/components/pico){target="_blank"}
    

