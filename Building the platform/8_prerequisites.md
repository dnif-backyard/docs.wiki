## Metadata_Start
## title: Prerequisites
## original-url : https://docs.dnif.it/v91/docs/prerequisites
## Metadata_End
To install DNIF, you need to meet the following prerequisites:

## Operating System

* Supports 64-bit (20.04 LTS) versions of Ubuntu. 

## Port Configurations

|Protocol|Port|Inbound|Outbound|Source and Destination|
|---|---|---|---|---|
|TCP|80|Public|| Public/ External - DNIF Console|
|TCP|443| Public||Public/ External - DNIF Console|
|TCP|8080|Internal|Internal|<li>AD - CO <li> DNIF Console - CO <li> CO - DN Master <li> DN - CO|
|TCP|25|-|SMTP Server||
|TCP|10000|Internal|Internal|<li> AD - DN <li> CO - DN <li> DN - DN Master|
|TCP|9000|Internal|Internal|<li> AD - DN <li> CO - DN <li> DN - DN Master|
|TCP|9870|Internal|Internal|<li>AD - DN <li> CO - DN <li> DN - DN Master|
|TCP|7077|Internal|Internal|<li> AD - DN <li> CO - DN <li> DN - DN Master|
|TCP|9866|Internal|Internal|<li> AD - DN <li> CO - DN <li> DN -DN Master|
|TCP|9864|Internal|Internal|<li> AD - DN <li> CO - DN <li> DN - DN- Master|
|TCP|8081|Internal|Internal|<li>AD - DN<li> CO - DN <li> DN - DN Master|
|TCP|8000|Internal|Internal|<li>DNIF Console - CO|
|TCP|8090|Internal|Internal|<li> DNIF Console - CO|
|TCP|443|Internal|Internal|<li>DNIF Console - CO|
|TCP|1443|Internal|Internal|<li>DNIF Console - CO|
|TCP|2379|Internal|-|DNIF Console, DN, AD, CO - DNIF Console, DN, AD, CO|
|UDP/TCP|514|Public|-|Public/ External - AD|
|UDP/TCP|10000|Public|-|Public/ External - AD|
|TCP|6379|Internal|Internal|DNIF Console, DN, AD, CO - DNIF Console, DN, AD, CO|
|TCP|8086|Internal|Internal|<li>AD - CO <li>DNIF Console - CO <li>CO - DN Master<li>DN - CO|


## Component Prerequisites

The below section includes the prerequisites for each component.

### Core

Core is the management interface used for registering and managing components for a DNIF Cluster.

#### Requirements

* Install Docker (latest version) on host, where Core is to be set up. The Docker version should be v19 or above. For Docker instructions for installing the software refer:  [https://docs.docker.com/engine/install/ubuntu/](https://docs.docker.com/engine/install/ubuntu/){target="_blank"} 
* Install Docker Compose  (latest version)  For more information, refer [https://docs.docker.com/compose/install/](https://docs.docker.com/compose/install/){target="_blank"}  
* Install openjdk14 on the same host, where Core and Datanode Master is hosted
refer below commands to install openjdk14

```
- sudo apt-get update 
- sudo apt install openjdk-14-jdk
```

* Set the below parameters to /etc/sysctl.conf on the host using below commands:

```
vi /etc/sysctl.conf

#memory & file settings
fs.file-max=1000000
vm.overcommit_memory=1
vm.max_map_count=262144
#n/w receive buffer
net.core.rmem_default=33554432
net.core.rmem_max=33554432
```

* Reload the settings via:

```
sysctl -p
```

* For installation of Core using docker compose, refer [Components and Sequence](/v91/docs/components-and-sequence){target="_blank"}  

### DNIF Console

The DNIF Console allows you to monitor, manage all the components and its services.

#### Requirements

* Install Docker (latest version) on host, where DNIF Console is to be set up. The Docker version should be v19 or above. For Docker instructions for installing the software refer:  [https://docs.docker.com/engine/install/ubuntu/](https://docs.docker.com/engine/install/ubuntu/){target="_blank"} 
* Install Docker Compose (latest version)  For more information, refer [https://docs.docker.com/compose/install/](https://docs.docker.com/compose/install/){target="_blank"}
* Set the below parameters to /etc/sysctl.conf on the host using below commands:

```
vi /etc/sysctl.conf

#memory & file settings
fs.file-max=1000000
vm.overcommit_memory=1
vm.max_map_count=262144
#n/w receive buffer
net.core.rmem_default=33554432
net.core.rmem_max=33554432
```

* Reload the settings via:

```
sysctl -p
```

* For installation of DNIF Console using docker compose, refer [Components and Sequence](/v91/docs/components-and-sequence){target="_blank"}   

### Datanode

Datanode is a component of the DNIF solution that ensures the scalability to handle your data storage and the computation of DQL queries and databases.

:::(Info) (Note)

* There can be only one Datanode Master.
* There can be multiple Datanodes.
* The bifurcation for Datanode master and Datanode is done from the User Interface. For more information, refer to the [Onboarding Components](/v91/docs/onboarding-components){target="_blank"} document.
:::

#### Requirements

* Install Docker (latest version) on host, where Datanode is to be set up. The Docker version should be v19 or above. For Docker instructions for installing the software refer:  [https://docs.docker.com/engine/install/ubuntu/ ](https://docs.docker.com/engine/install/ubuntu/){target="_blank"}
* Install Docker Compose (latest version)  For more information, refer [https://docs.docker.com/compose/install/](https://docs.docker.com/compose/install/){target="_blank"} 
* openjdk14 should be installed on host, refer below commands to install openjdk14

```
- sudo apt-get update 
- sudo apt install openjdk-14-jdk
```

* Set the below parameters to /etc/sysctl.conf on the host before container starts using below commands:

```
vi /etc/sysctl.conf

#memory & file settings
fs.file-max=1000000
vm.overcommit_memory=1
vm.max_map_count=262144
#n/w receive buffer
net.core.rmem_default=33554432
net.core.rmem_max=33554432
```

* Reload the settings via:

```
sysctl -p
```

* For installation of Datanode using docker compose, refer [Components and Sequence](/v91/docs/components-and-sequence){target="_blank"}  
:::(Info) (Note)
:::

### Adapter

The Adapter is the connection between the data sources and DNIF. It is used to collect, parse, enrich, and store log events. 

#### Requirements

* Install Docker (latest version) on host, where Adapter is to be set up. The Docker version should be v19 or above. For Docker instructions for installing the software refer:  [https://docs.docker.com/engine/install/ubuntu/ ](https://docs.docker.com/engine/install/ubuntu/){target="_blank"}
* Install Docker Compose (latest version)  For more information, refer [https://docs.docker.com/compose/install/](https://docs.docker.com/compose/install/){target="_blank"}
* Set the below parameters to /etc/sysctl.conf on the host using below commands:

```
vi /etc/sysctl.conf

#memory & file settings
fs.file-max=1000000
vm.overcommit_memory=1
vm.max_map_count=262144
#n/w receive buffer
net.core.rmem_default=33554432
net.core.rmem_max=33554432
```

* Reload the settings via:

```
sysctl -p
```

* For installation of Adapter using docker compose, refer [Components and Sequence](/v91/docs/components-and-sequence){target="_blank"}   

:::(Info) (Note)
Ensure that all the prerequisites mentioned in this document are met before proceeding with [Components and Sequence](/v91/docs/components-and-sequence){target="_blank"}.
:::
