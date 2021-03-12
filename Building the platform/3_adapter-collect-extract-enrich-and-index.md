## Metadata_Start
## title: Adapter - Collect, parse, enrich and index
## original-url : https://docs.dnif.it/v91/docs/adapter-collect-extract-enrich-and-index
## Metadata_End
## Overview
The Adapter (AD) is responsible for collecting events from different log sources using different transports to indexing events into the data lake. Below are the functions performed by the AD - 
 
* **Ingestion** - connecting to and from the various event sources, in different formats as delivered by the source. The AD has [multiple connectors](https://support-center.document360.io/v91/docs/supported-connectors) natively installed to collect events beamed on various protocols and provider types. 
* **Extraction** - parsing out key data points from the event log to form the meta layer of the event log, each extractor is built specifically for the log source and is tuned and tested to extract only what is going to be required for analytics. Extractors are available in the open format to extend, expand and customize.
* **Enrichment** - layering additional information on the event to bring context and make the event relevant to the environment. Most common enrichments include geolocation, threat intelligence, local active directory / authentication system etc.
* **Indexing** - bunching events into relevant buckets in order to speed up access and allocating disk on the most optimized part of the cluster.

## Scaling your setup
The DNIF AD is built to perform (see section on benchmarks) at an extremely large scale. However there might be a need to scale beyond the capacity of an AD or there might be a need to create a highly available setup. DNIF Adapters are best scaled using loadbalancers in software / hardware form or using a DNIF PICO to create an active / active failover setup.

* **Using loadbalancers** - a DNIF AD can be mapped to receive events through a loadbalancer, where events from the different source devices are sent to a loadbalancer. This loadbalancer sequences events across a group of adapters that are programmed to receive events from the loadbalancer. Multiple adapters can be running the same configuration to ensure the outcome of two different adapters is the same.
* **Using DNIF Pico** - a DNIF PC can be configured to act as a loadbalancer between multiple adapters. The pico can send events to multiple adapters and if an adapter is not reachable it would send events to the remaining adapters in the set.

A pico also has the ability to send the same event to multiple adapters, this configuration is typically useful in environments that have an active site and a disaster recovery site. Each event is forwarded to both the sites, and the adapters can be running the same configuration across sites.

## Management
Your AD can be centrally managed from the DNIF console, the AD has extensive telemetry and logging enabled by default that enables the administrator to centrally monitor the health and capacity of each AD in one view. The AD console allows you to -

* Induct an AD into the cluster
* Configure, start / stop services on an AD
* Investigate logs for configuration or failure scenarios
* Monitor the usage / capacity and health
* Enable / configure / disable connectors
* Manage extractors
* Create data partitions using SCOPE

## Benchmarking
The AD is a highly performant component, it has been benchmarked to be the best in class in the industry and also be able to perform process intensive tasks without a pile of hardware resources. The AD has been substantially refined from what shipped with DNIF v8 or when comparing with competitors in the SIEM space.

:::(Warning) (Events Per Second (EPS))
Although DNIF is licensed in volume of data processed every month, EPS is still a consideration for estimating the amount of resources required for the AD. Irrespective of volume the AD is expected to process a certain number of events every second to keep up with the inward flow.
:::

An AD installed on a standard off-the-shelf low cost hardware (8 cores, 16 threads, 64GB memory and 250GB SSD as storage) should be able to process between 20,000 Events Per Second (EPS) to 60,000 EPS depending upon the average log size involved and varacity in log events ingested

### Failsafe limits
Your AD is built to avoid failures, although each AD comes with strong capacity to process events they are designed to ensure they do not get overwhelmed by a flood condition. Depending upon the compute available each AD automatically sets up a threshold. If the event flow is beyond the threshold the AD will make several attempts to accomodate excess before executing a strict limit on incoming events.
