## Metadata_Start
## title: Investigating non-standard events
## original-url : https://docs.dnif.it/v91/docs/investigating-non-standard-events
## Metadata_End
* Brief about what is an extractor - helps you extract meta data from events
* Each event is run through an extractor to extract meta data
* If a event doesn't comply to the standard format 
    * Minor differences will result in a NEF (No Event Found) - Explain - NEF
    * Major differences will result in an NLF (No Log Found) - Explain - NLF
    * Major differences could also result in a PTO (parser timer out)
        * Depending upon the complexity each event takes time to pass through
        * In case of a mis-match of the extractor and the event, the pass takes longer
        * If that time is beyond a preset threshold, the pass times out - event is marked as PTO (parser time out) link to (Investigating PTO events)
    * Minor differences could also lead to a slow parsing rate - where the event extraction process takes longer than normal, as it tries to deal with the unintented variation
* Here is how to identifty the change in format
    * Check previous log formats for the same device - help on how to
    * Validate with vendor if the logs are native format
* Below are the remedial options
    * Could be because of some intermediate forwarder - like an aggregator, a SIEM or a syslog server
    * Could be because of a custom format configured at the log source
    * Could be because of event cropping - link (Investigate event cropping)
    * Product update could result in the change - link (Request an extractor enhancement)
