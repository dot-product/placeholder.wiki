### TCP/IP protocol stack

* It is 4 layer system
* Each layer has its own functionality

| Layer | Protocols | Devices | Unit of trasfer | Address |
|---|---|---|---|---|
|Application | SMTP,HTTP, telnet | | Data | 
|Trasnsport | TCP,UDP | Segment | 16 bit port|
|Network | IP, ICMP,IGMP | Router | Packet | 32-bit IP|
|Data link && Physical | Ethernet | Switch, Hub,Repeater,NIC | Frames | 48-bit MAC|


MTU(Maximum Transmisison Unit) it is 1500 bytes by default in Ethernet
Path MTU : smallest MTU of any data link that packets traverse between the hosts

How to identify path MTU in linux ?
