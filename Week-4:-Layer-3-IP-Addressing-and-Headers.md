Information on this page may be paraphrased or copied from Champlain College materials. Avoid coping as you may be committing plagiarism. This is for note-taking and academic purposes only.

*** 

# Lab 4-1: IP/ICMP Lab

This lab used Wireshark capture to analyze ICMP packets, namely ICMP packets sent as a part of the traceroute command. 

### Relationship Between ICMP, TraceRoute, and TTL

The traceroute command uses the Time-To-Live (TTL) of ICMP packets to determine the IP addresses of the hops along the path to the destination. Traceroute sends out multiple ICMP packets, all with increasing TTL values. TTL values are counted by hops -- so, when an ICMP packet reaches a router, it's TTL is decreased by one. If a router receives an ICMP packet with a TTL of 1, the TTL goes down to 0 and a TTL Exceeded message is sent back to the original sending device (the device that initiated the traceroute).


The TTL Exceeded message holds the IP address of the sender. So, with each TTL Exceeded message, the traceroute device is able to record the IP address of that hop, and thus is able to build a path of hops to the ultimate destination.


Reference: https://obkio.com/blog/traceroutes-what-are-they-and-how-do-they-work/


# Lab 4-2: Packet Tracer - Single Router Lab

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/0987cbea-3862-443e-8d91-a23a692d3796)
* This is a screenshot of my router from this lab after setting up two different networks connected to the same router: 10.0.0.0/24 and 20.0.0.0/24. The show ip route command brought up the routing table in the CLI of the router. 

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/a4a88654-1fea-459a-8b25-f41825e23af0)
* This is a screenshot of the IOS Command Line Interface (CLI) of the commands that went through while I was using the config tab in the router. 

More documentation on how to use the basic features of Packet Tracer can be found in my NET-150 notes here: https://github.com/savannahc502/SavC-TechJournal-FirstYear/wiki/NET-150_SP23#week-2-creating-and-observing-lans. 

# Lab 4-3: Packet Tracer - 2 Router Lab

### Saving Router Configurations and Navigating CLI 

Use the same file from lab 4-2 and create the 30.30.30.0/24 network.

Set up 2 PCs: 
* PC5: 30.30.30.105, 30.30.30.1 DG, NM 255.255.255.0
* PC6: 30.30.30.106, 30.30.30.1 DG, NM 255.255.255.0

Add a 2950-24 switch and connect using straight-through cables to the PCs.

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/3f5b1bb8-4ffe-414d-81cd-b2f2d1f80502)

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/31ff9ae4-96b6-422f-ac6d-df2ac1d2a87a)
* Set up an 1841 router with an IP address on Fa0/0 of 30.30.30.1 --> this is the default gateway.
* In the CLI, type `enable` to get to the router# (root) line (you may need to type `exit` beforehand). 
* Type `copy run start` to save the changes (this is important so during restart, the router configurations save). 

### Adding Serial Connections Between Routers

Add Serial Ports to Routers
* Make sure you saved the configurations first 
* Select the Physical Tab on the router 
* Click the Power Button to Off (see diagram below)
* Drag a WIC-1T interface card into the left slot (Slot 1)
* Turn the power back On
* Do this for both routers you're connecting

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/6028ed10-18f5-440b-8144-12f686273e0b)
* In the serial0/1/0 configuration table, configure the IPv4 address to 1.1.1.1 with a subnet of 255.255.255.252 (this subnet allows only two devices on the network). 
* Configure router one the same, with an IPv4 address of 1.1.1.2
* Connect routers with the serial cable (right lightning bolt) 

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/44a8e9db-480f-4784-bb81-284e64dc2dd3)
* The PCs on the different networks will not be able to communicate until the routing tables are configured on Router 1 and Router 0. To do this, we will use RIP, which will allow the routers to broadcast their routing tables to the entire network -- all receiving routers will update their tables accordingly. 
* In the configuration tab, go to RIP and add the missing networks for the respective routers
* Note that for now, the router will assume a network of 255.0.0.0 -- for the scope of this lab, this is okay. 
* `copy start run` for both routers again
* should be all set
