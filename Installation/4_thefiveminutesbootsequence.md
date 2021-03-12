## Metadata_Start
## title: The Five Minutes boot sequence
## original-url : https://docs.dnif.it/v91/docs/thefiveminutesbootsequence
## Metadata_End
With DNIF we are constantly trying to dial-it-down, making it easy for you to go from download to dashboard in record time. This article will take you through this process in FIVE Minutes!

## Pre - requisite

In this deployment we will use 64 bit Ubuntu 20.04 LTS as the base operating system, along with Docker for containerization.

Each component should be installed/configured separately, and should be configured in the following sequence.

* Core
* DNIF Console
* Datanode(s)
* Adapter


## Automated Installation

All DNIF components can be installed using a single command, this is a helper script that prepares the host operating system, installs the required dependencies, downloads container images and boots up fresh new containers. 

1. Execute this command every time you install a new component.

```
sudo bash -c "$(curl -s https://raw.githubusercontent.com/dnif/installer/latest/install.sh)"
```

2. The installation will perform basic OS checks and will prompt you to pick a component you would like to install. The Installation process will be initiated for the particular component automatically.

![image.png](https://cdn.document360.io/41644e2e-65f8-4981-aaf1-d48806f846a9/Images/Documentation/image%28860%29.png){height="" width=""}

3. During the installation of Core a message prompt, **Enter Core IP**, will be displayed, here enter the private IP address of the system where you are installing Core.
4. During the installation of the datanode a message prompt, **To install openjdk14 type YES or NO** will be displayed. Enter **Yes** to proceed with the installation.
5. Once the DNIF Console is up and running you can enter the IP address on the browser to [Boot Up your First Cluster](/v91/docs/bootup-your-first-cluster){target="_blank"}.

:::(Info) 
* Begin the installation with the Core (CO), as it controls and manages the cluster. All components will need the host address of the CO so it can find the cluster head at first boot.
* It's recommended to use the private address of the CO, so all the cluster crosstalk remains internal.
* At the end of each installation you should see the outcome of docker ps, you should see your container in the running state.
:::

