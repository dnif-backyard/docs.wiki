## Metadata_Start
## title: ports
## original-url : https://docs.dnif.it/v91/docs/ports
## Metadata_End
## Port Configurations
(excluding internal)
|Protocol|Port|Inbound|Outbound|Source and Destination|
|---|---|---|---|---|
|TCP|80|Public|| Public/ External - DNIF Console|
|TCP|443| Public||Public/ External - DNIF Console|
|TCP|25|-|SMTP Server||
|TCP|2379|Internal|-|DNIF Console, DN, AD, CO - DNIF Console, DN, AD, CO|
|UDP/TCP|514|Public|-|Public/ External - AD|
|UDP/TCP|10000|Public|-|Public/ External - AD|


## Port Configurations 
(including internal)

|Protocol|Port|Inbound|Outbound|Source and Destination|
|---|---|---|---|---|
|TCP|80|Public|| Public/ External - DNIF Console|
|TCP|443| Public||Public/ External - DNIF Console|
|TCP|8080|Internal|Internal|<li>AD - CO <li> DNIF Console - CO <li> DN - CO|
|TCP|25|-|SMTP Server||
|TCP|10000|Internal|Internal|<li> AD - DN <li> CO - DN|
|TCP|9000|Internal|Internal|<li> AD - DN <li> CO - DN|
|TCP|9870|Internal|Internal|<li>AD - DN <li> CO - DN|
|TCP|7077|Internal|Internal|<li> AD - DN <li> CO - DN|
|TCP|9866|Internal|Internal|<li> AD - DN <li> CO - DN|
|TCP|9864|Internal|Internal|<li> AD - DN <li> CO - DN|
|TCP|8081|Internal|Internal|<li>AD - DN<li> CO - DN|
|TCP|8000|Internal|Internal|<li>DNIF Console - CO|
|TCP|8090|Internal|Internal|<li> DNIF Console - CO|
|TCP|443|Internal|Internal|<li>DNIF Console - CO|
|TCP|1443|Internal|Internal|<li>DNIF Console - CO|
|TCP|2379|Internal|-|DNIF Console, DN, AD, CO - DNIF Console, DN, AD, CO|
|UDP/TCP|514|Public|-|Public/ External - AD|
|UDP/TCP|10000|Public|-|Public/ External - AD|
|TCP|6379|Internal|Internal|DNIF Console, DN, AD, CO - DNIF Console, DN, AD, CO|
|TCP|6380|Internal|Internal|DN-DN|
|TCP|6381|Internal|Internal|AD-AD|
|TCP|8086|Internal|Internal|<li>AD - CO <li>DNIF Console - CO <li>DN - CO|
