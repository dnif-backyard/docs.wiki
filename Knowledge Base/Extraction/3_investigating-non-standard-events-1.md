## Metadata_Start
## title: Investigating non-standard events Review
## original-url : https://docs.dnif.it/v91/docs/investigating-non-standard-events-1
## Metadata_End
## Extractors

Extractor helps you to extract metadata from events by identifying what parsers should be applied to the incoming events. Normalization can be applied to incoming logs i.e. taxonomy can be applied across devices.

## Types of non standard events
DNIF has the capability of automatically detecting whether an event was parsed correctly and if not, identifying the exact reason of failure. The  failed events are categorized as follows: 

### NLF - No Log Found

NLF is set on the event when the device was not assigned to a specific log type. When a device is added to the DNIF platform we are required to define the parsers that will be applied to the device. Each device could be assigned one or more parsers and if the primary format of these parsers do not match the log event, then that event will be marked as NLF.

### NEF - No Event Found

NEF is set on the event when DNIF could identify the log type but could not find the specific event that was received. Example, MySQL can send multiple types of logs - some events are related to authentication, while some are related to creation or deletion of tables. These events are different and have different event formats. DNIF has a parser written for each event log and if the parser is not able to find the specific event then the event will be marked as NEF.

### PER - Parser Error
PER is set on events that trigger a parser error, meaning that the match is not complete.

### DNF - Device Not Found
DNF is set on events that are received from hosts that have not been integrated yet, but are already sending data to the DNIF platform. In this case, all the events sent by the host will be received and indexed but these events will not be parsed. 

### PTO (Parsing Timeout): 

PTO is set on events for which the parsing time has been expired. If the log event has not finished parsing, it will stop the parsing and proceed with the next log event for parsing. 

## Parsing Issue possibilities
Listed below are the reasons that cause Parsing Obstacles

* Standard Format Compliance
    * Unassigned Devices (NLF)
    * Unidentified Events (NEF)
    * Non integrated Devices (DNF)
    * Extractor and event mismatch (PTO)

## Investigate non standard events

* Check previous log formats for the same device - help on how to
* Validate with vendor if the logs are native format-Report the issue to the Vendor who built the parser and confirm that the events are transmitted in the native format. 

## Discoveries and Resolutions








