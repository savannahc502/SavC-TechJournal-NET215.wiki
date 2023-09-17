## Default Routes Video
* Routers can add a `default route` aka `gateway of last resort` to their tables that will be used if the destination network is not in the table. 
* Do not confuse default routes with default gateways

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/5217e9aa-0677-49cf-aedf-56c338e86647)

## Dynamic Routing Intro Video
* `Routing protocols` are used to exchange routing information between routers, and such information is used to build the routing table. 

_**Two Types of Routing Protocols:**_
1. `Interior Gateway Protocols (IGPs)`: Refers to processes running on routers inside an organization's network. Commonly used IGPs are `Routing Information Protocol (RIPv2)` and `Open Shortest Path First (OSPF)`.
2. `Exterior Gateway Protocols (EGPs)`: Refers to processes running between routers bordering directly connected ISP networks. Commonly used EGP is the `Border Gateway Protocol (BGP)`.

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/c16379d1-5a64-4cf1-be8c-058a533178be)

## ICMP Video

## IP Intro Video
* Layer three job is to deliver messages to devices on other networks. The most common protocol is the Internet Protocol (IP). 
* `Addressing`: mechanism to identify both the network address, as well as a unique host address of a device interface. The first three numbers of an IP address are the Network ID, and the last number is the host ID. 
* `Routing Delivery`: IP addressing allows intermediary devices, like routers, to route a packet when its destination is on an outside network. 
* `Fragmentation and Reassembly`: IP addresses can fragment IP datagrams into pieces, and then reassemble them on the destination device. This is useful because Layers 1-2 have maximum size limits. 

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/3e14ac8c-1ecd-4454-88bb-8d9281d9cf89)
* This is what the IP Header looks like. Headers are the information for packets that precede the data.
* `Time to Live (TTL)` Field is important because if the packet cannot find its destination, it will clog up the network by bouncing around indefinitely. The TTL in the IP Header is set when the datagram is created, and it is decreased by one as it passes each router. 255 max. At 0, the ICMP is discarded.

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/ba674728-a0b3-4315-ba9e-1f66eb644885) 

## OSPF Video
* The Open Shortest Path First (OSPF) is the most popular IGP because it can be scaled well. Routers figure out who their neighbors are, and after the initial conversation, they only send keep-alives and link state updates with changes. Uses bandwidth to make route selections. 
* Adjacent routes send a "hello"/keep-alive message every 10 seconds. They also send changes when they occur, called `Link-State Advertisements` (LSAs). 

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/35a6442c-dc27-48b0-89a9-8c3dc5a43d0d)

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/544d1545-eda0-4d36-a8bf-8841072258ff)

## RIPv2 Video
* 

## Static Routing Intro Video

## Routing Tables Video