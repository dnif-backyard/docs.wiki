## Metadata_Start
## title: Before You Embark On
## original-url : https://docs.dnif.it/v91/docs/before-you-begin
## Metadata_End
Before you install DNIF, ensure that the following requirements are met

## Operating System

* Supports 64-bit 20.04 LTS version of Ubuntu. 

## Port Configurations

|Origin|Destination|Port|Description|
|---|---|---|---|
|Console|hog.dnif.it|443/TCP|Required for licensing and software updates|
|Core|hog.dnif.it|443/TCP|Required for licensing and software updates|
|Public|DNIF Console|443/TCP|Required for console access from browsers|
|Public|Adapter|514/UDP, TCP|Required for log forwarding to adapters over syslog|
|Public|Adapter|7426/TCP|Required for log forwarding from PICO to Adapters|
|Internal |Internal|All Ports| Required for inter-component communication. Recommended that all components of the DNIF cluster excluding remote collection agents reside in the same subnet. |
