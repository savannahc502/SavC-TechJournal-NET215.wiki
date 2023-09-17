## Default Routes Video
* Routers can add a `default route` aka `gateway of last resort` to their tables that will be used if the destination network is not in the table. 
* Do not confuse default routes with default gateways

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/5217e9aa-0677-49cf-aedf-56c338e86647)

## Dynamic Routing Intro Video
* `Routing protocols` are used to exchange routing information between routers, and such information is used to build the routing table. 

_**Two Types of Routing Protocols:**_
1. `Interior Gateway Protocols (IGPs)`: Refers to processes running on routers inside an organization's network. Commonly used IGPs are `Routing Information Protcol (RIPv2)` and `Open Shortest Path First (OSPF)`.
2. `Exterior Gateway protocols (EGPs)`: Refers to processes running between routers bodering directly connected ISP networks. Commonly used EGP is the `Border Gateway Protcol (BGP)`.

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/c16379d1-5a64-4cf1-be8c-058a533178be)

## ICMP Video

## IP Intro Video
* Layer three job is to deliver messeeges to devices on other networks. The most common protocol is the Internet Protocol (IP). 
* `Addressing`: mechanism to identify both the network address, as well as a unique host address of a device interface. The first three numbers of an IP address is the Network ID, and the last number is the host ID. 
* `Routing Delivery`: IP addressing allows intermediary devices, like routers, to route a packet when it's destination is on an outside network. 
* `Framentation and Reassembly`: IP addresses can fragment IP datagrams into pieces, and then reassembly them on the destination device. This is useful because Layer 1-2 have maximum size limits. 

## OSPF Video

## RIPv2 Video

## Static Routing Intro Video

## Routing Tables Video