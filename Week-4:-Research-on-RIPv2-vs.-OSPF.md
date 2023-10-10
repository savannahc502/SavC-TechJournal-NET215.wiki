Information on this page may be paraphrased or copied from Champlain College materials. Avoid coping as you may be committing plagiarism. This is for note-taking and academic purposes only.

*** 

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/66078aa2-512f-4b63-9595-6e5122b2a8a4)

### Routing Information Protocol v2 (RIP v2):
* RIP (Routing Information Protocol) is a “distance-vector algorithm,” which means it determines the path of a packet on the network based on the least amount of hops between routers. 
* Every router that uses RIP maintains a list of all routers and their destinations, known as the routing table. The routing table maps the most efficient routes to get between interconnected LANs using hop counts (the number of routers between the source and destination). 
* Routers using RIP broadcast their routing table every 30 seconds to their neighbors (directly connected routers on the same network segment). 
* Routers receiving a RIP broadcast will update their own tables with new information, such as a shorter path with fewer hops. 

> Reference: https://www.techtarget.com/searchnetworking/definition/Routing-Information-Protocol 

### RIP and Route Distance Metric
* RIP uses hop counts to measure the distance between the source and destination. The hops are the number of routers a packet needs to travel between in order to get from the source to the destination. The hop count is known as RIP’s Route Distance Metric. The maximum is 15 hops. 

> Reference: https://www.sciencedirect.com/topics/computer-science/maximum-hop-count#:~:text=RIP%20has%20a%20hop%20count,before%20arriving%20at%20its%20destination 

### Limitations of RIP on a Large Network
* Hop Count Max: Since the maximum of RIP is 15 hops, RIP cannot be scaled to very large networks. The hop count metric also becomes less reliable and accurate as the network grows larger.
* Bandwidth: Since RIP sends out a broadcast every 30 seconds, RIP clogs up large networks with a lot of routers and uses a lot of bandwidth. 
* Slow Convergence: Converging routing tables, or combining knowledge of routing paths, can take a long time in larger networks because the updates have to be processed by each router. 
* RIP and VLSM: RIP protocol does not support Variable Length Subnetting. However, RIPv2 solves this issue – therefore, RIP in its original version is rare in today’s networks. 

> References: https://www.sciencedirect.com/topics/computer-science/routing-information-protocol, http://www.tcpipguide.com/free/t_RIPProtocolLimitationsandProblems.htm 

### OSPF vs. RIPv2
* RIPv2 is a Distance Vector Routing protocol, which uses hops to determine paths and lengths between routers for packets. It uses broadcasting to update the routing tables, which makes it difficult to scale to large networks. Conversely, OSPF is a Link-State Routing Protocol. It uses keep-alive messages and link state updates to transmit routing table information. Adjacent routes send a "hello"/keep-alive message every 10 seconds, which are small packets, and only send routing table updates when something changes – and it only broadcasts that singular change. OSPF also determines paths based on cost rather than hops. This makes it much more scalable since it takes up less bandwidth on the network. 

> Reference: https://github.com/savannahc502/SavC-TechJournal-NET215/wiki/Week-4-Preview%3A-Dynamic-Routing%2C-RIP%2C-ICMP%2C-and-More#ospf-video 

### OSPF and Cost Metric
* The cost metric is how OSPF determines the paths it will map for routing purposes. When determining paths, OSPF associates a cost with each path – that is, the delay (time and other factors) it would take to send a packet across the path between each router. If a path goes through more routers (more hops) but its cost (time) is short, OSPF will prioritize the low-cost path. The determination of a path’s cost is done using Dijkstra’s algorithm, and using such an algorithm, OSPF will map out the topography of the network. The algorithm is complex and is not necessary for the scope of this assignment. 

> References: References: https://www.techtarget.com/searchnetworking/definition/OSPF-Open-Shortest-Path-First?Offer=abMeterCharCount_var3, https://orhanergun.net/ospf-cost#:~:text=The%20OSPF%20cost%20is%20calculated,the%20more%20preferable%20the%20link 