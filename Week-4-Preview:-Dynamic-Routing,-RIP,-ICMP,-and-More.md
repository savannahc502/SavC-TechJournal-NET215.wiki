Information on this page may be paraphrased or copied from Champlain College materials. Avoid coping as you may be committing plagiarism. This is for note-taking and academic purposes only.

*** 

## Default Routes Video
* Routers can add a `default route` aka `gateway of last resort` to their tables that will be used if the destination network is not in the table. 
* Do not confuse default routes with default gateways

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/5217e9aa-0677-49cf-aedf-56c338e86647)

## Dynamic Routing Intro Video
* `Routing protocols` are used to exchange routing information between routers, and such information is used to build the routing table. This is used when the final destination of a packet is on another network and the datagram must be delivered. Layer three. 

_**Two Types of Routing Protocols:**_
1. `Interior Gateway Protocols (IGPs)`: Refers to processes running on routers inside an organization's network. Commonly used IGPs are `Routing Information Protocol (RIPv2)` and `Open Shortest Path First (OSPF)`.
2. `Exterior Gateway Protocols (EGPs)`: Refers to processes running between routers bordering directly connected ISP networks. Commonly used EGP is the `Border Gateway Protocol (BGP)`.

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/c16379d1-5a64-4cf1-be8c-058a533178be)

## ICMP Video
* `Internet Control Messaging Protocol (ICMP)` -- A protocol designed as a maintenance tool to test connectivity. There's typically no data to send other than the header, and the ping command usually employs this protocol. This protocol falls under IP usage. 
* ICMP contains two message types: messages to report errors and to obtain information. 
* `Echo Requests and Echo Replies`: the terms used by the ping/ICMP protocol to test connectivity. 
* Errors: When a datagram cannot be delivered successfully due to no route or a timeout, an error is sent to the sender. 

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/a08bd9bd-15bd-459a-a0cd-acc21ba8b65d)
* This is the structure of the ICMP packet

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/0fc2445f-bd6b-4a2a-9751-fbdce6f4c58b)
* These are the different types that may appear and their meanings. The code, a separate value, will let you know which specific error occurred. 

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/2d9b306c-96a2-45dc-964d-87b7b28aaa00)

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
* RIPv2 (Routing Information Protocols) sends out broadcasts with their entire routing table every 30-60 seconds. 
* `RIPv2 is a Distance Vector Routing Protocol`. This means that the routing preference is based on hops, or how many routers are between networks. 
* RIPv2 is very easy to set up -- you're finding the "next hop" for each router. However, all of the broadcasts take up a lot of space on the network and therefore are not as scalable as the OSPF LSA alternative. 

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/cf52ce47-8a44-462e-85bd-d51972400cb2)

## Static Routing Intro Video
* Routers are devices that transfer packets between different networks, and they tend to represent the boundary between two networks. IP addresses are used by routers because they contain the Network ID of a device in order to identify which network it belongs to. 
* Routers inspect layer 3 headers of packets and make decisions based on the IP address info. 

## Routing Tables Video
* A router will consult its `routing table` when determining where to send a packet. 
* Routing tables require four pieces of information: `Network address, subnet mask, next hop, and interface.` 
* Routing tables will often also have distance (hop count to the network) and preference. 
* Switching is Layer 2, and Routing is Layer 3. 
* Switches look at Layer 2 headers, monitor MAC address, and keep a MAC table. 
* Routers look at Layer 3 headers, build tables based on network IDs and the IP of the next router. 

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/0d156cc5-c75c-4a54-a980-20470c1762d5)

