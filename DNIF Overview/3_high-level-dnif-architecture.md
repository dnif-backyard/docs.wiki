## Metadata_Start
## title: DNIF Architecture
## original-url : https://docs.dnif.it/v91/docs/high-level-dnif-architecture
## Metadata_End
DNIF accumulates data from diverse data sources and provides an awareness to businesses so that they can stay ahead of the ever evolving user behaviors. The scalable log data collection and threat detection uses an extremely cost effective solution that caters to high scalability across geographies. You are presented with the most up-to-date threat intelligence, so that you can quickly detect and mitigate emerging attacks. This architecture offers you a library of ready-to-use actions and the ability to build your own, all without being a burden on your budget.

You are offered with unlimited, scalable log data collection and threat detection using behavioral and ML driven analytics. The built-in automated workflows ensure a seamless and consistent response to all the security incidents in your environment.

![DNIF Architecture New.jpg](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/DNIF%20Architecture%20New.jpg){height="" width=""}

The above DNIF Architecture encapsulates the following components:

## Adapter

Adapter is a component of DNIF, responsible for ingestion of data from various sources over different protocols, processing the data, extracts, enriches data.

### Collect

All the events from multiple data sources across the enterprise are collected, this forms the raw data for our further data investigation and analytics. Collection is done using industry standard protocols such as syslog which is supported by most devices as well as you can collect from custom protocols using connectors within the platform. 

### Extract

In this stage, streams are auto-detected and  relevant extractors are applied to the incoming events. Depending upon the format followed by the log source, extractors use different strategies to extract events. 

### Enrich

In this stage, events are enriched with details such as  geolocation information, internal network details, time stamps, machine details, and asset data.  Data Enrichment process of adding context to the data, helps a great deal during investigations and assists security teams to triage alerts faster.

### Store

In this stage, Adapter pushes the enriched and raw log data into the datanode.

## Datanode

A scalable component of the DNIF solution that handles your data storage and query execution. It handles all the computations, interactive queries, and streams processing in data analysis pipelines. You can also configure the Replication, Retention and Compression levels independently for different data streams stored within the datanode.

## Core

Core is the central component of DNIF architecture used to power the DNIF Console. Tracks and manages all the functionalities of DNIF components. It ensures resources are used efficiently for the smooth  functioning of DNIF.


## DNIF Console

The DNIF Console allows you to monitor, manage all the components, users and services. Users can efficiently interact with the data through search, query and visualization. Service lifecycle of all the components can be easily managed i.e. start/ restart/stop. The Health status of all the components can be monitored and appropriate action can be taken. The display of various components in charts and graphs would reduce the time taken to make decisions.

This hyperscalable DNIF solution offers better technological advantages for effective security event management.
