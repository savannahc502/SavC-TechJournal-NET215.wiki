Information on this page may be paraphrased or copied from Champlain College materials. Avoid coping as you may be committing plagiarism. This is for note-taking and academic purposes only.

***

# VLAN Intro Video
A VLAN is: A group of devices on one or more LANs that are configured to communicate as if they were attached to the same wire, when instead they are located on a number of different segments. Because VLANs are based on logical instead of physical connections, they are extremely flexible. 

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/59673c5c-99c6-4067-bfae-789d20a7bef2)

VLANs define broadcast domains in a Layer 2 Network
* A broadcast domain is the set of all devices that will receive broadcast frames originating from any device with the set
  - If there is a device within the VLAN broadcasting, we will send only to other machines in the VLAN regardless of which devices are physically connected to that switch. 
* Broadcast domains are typically bounded by routers because routers do not forward broadcast frames 
 
![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/3b4a7f5c-974c-40db-8358-794c10376925)
* With proper VLAN configuration, a broadcast from A1 would only be received by A2 and A3

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/3e278ead-b11d-4aa8-98f7-04d122ccce32)
* `Traffic cannot pass directly to another VLAN` (between broadcast domains) within the switch or between two switches. To interconnect two different VLANS, you have to use routers or Layer 3 switches. 
* VLANs are often associated with IP subnetworks. For example, all of the end stations in a particular IP subnet belong to the same VLAN. `Traffic between VLANs must be routed`. 

# Configuring VLANS Video
* When using VLANs, switch ports need to be configured/defined for the appropriate VLAN (the device can only support one VLAN) 
  - Two Types of Port Configurations: 
    - `Access`: An access port is for end-devices. Can only be assigned a single VLAN
    - `Trunk`: Trunk ports carry multiple VLANs and are used to connect switches. Allows for the VLANs to span across multiple switches. 
       - Trunk ports "tag" the packets with the VLAN ID number
       - The VLAN ID numbers must be consistent across switches 

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/a08b024f-d373-4f2b-88c3-90fe5a32980c)
Example: Picture above, the ports with the Blue and the Red computers would be Access Ports (can only be in one VLAN). The ports connecting the two switches are Trunked (send packets on multiple VLANs). 
* There is no router here, so the VLANs cannot communicate with one another 

Notes from NET-150 on Configuring VLANs in Packet Tracer: https://github.com/savannahc502/SavC-TechJournal-FirstYear/wiki/NET-150_SP23#week-11-vlans 

# VLAN Tagging Video
Trunk ports use VLAN tagging to know which VLAN to send an incoming packet to
* As packets are sent from one switch to another: 
  - A tag is added to the Ethernet header with the VLAN ID 
  - If untagged, assume that it is on the 'native' VLAN (default VLAN defined by Admin) 

IEEE 802.1Q (Dot1q)
* Dot1q is a common VLAN tagging standard for Ethernet
* The 802.1Q header is inserted into the Ethernet frame before crossing trunk ports

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/ad28d664-8726-4642-a51e-217947eb9735)
* Between the source address and EtherType field 
* 32 bit header (4 bytes) 
  - 16 bits is the Tag Protocol ID
  - Last 12 bits is the VLAN ID number

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/be514263-91ba-4e39-925c-795842d85763)
* Tag protocol identifier (TPID)
  - A 16-bit field set to a value of 0x8100 in order to identify the frame as an IEEE 802.1Q-tagged frame
* Tag Control Information (TCI) 
  - A 16 bit field containing the following subfields: 
    - Priority Code Point (PCP): 3bit field which refers to the IEEE 802.1p class of service
    - Drop Eligible Indicator (DEI): 1bit field used to indicate frames eligible to be dropped if congested
    - VLAN Identifier (VID): 12bit field specifying the VLAN

802.1Q field is only present in the header of packets sent between the ports that connect the two switches (trunk ports) 
* Layer 2 Header has the 802.1Q Field added to the Ethernet Header 

# DNS Intro Video
[SYS 255 DNS Overview Notes](https://github.com/savannahc502/SavC-TechJournal-SYS255/wiki/DNS-Overview-Notes)

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/274cbd64-1c0d-441b-9017-7bba140aebbf)

Overview:
* DNS Operates over UDP --> "short and simple," if query is lost, client will ask again
* `DNS uses UDP Port 53` as the server port and an ephemeral port on the client
  - May use TCP port 53, but rare
* DNS is a Request/Response Protocol 

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/a0f184ca-e052-497a-bc81-8ee53549a91a)
* Root DNS Servers: The 'Top' of the hierarchy, the authoritative name servers that server the DNS root zone
  * Configured as 12 named authorities, but in physical form, this is hundreds of servers
  * Keeps track of the location of TLD Servers 
* Top-Level Domain Server: Responsible for domains like .com, .net, .org, .gov and so on
* Authoritative Name Servers: The servers that actually provide the answer for a query about a specific name in a zone/domain
  - Ex: The IP addresses for google.com hosts can be answered by the ANSs for the google.com domain. 

# DNS Records Resolution Video
Authoritative Name Servers contain 'records' for the domains they are responsible for
* Resource Records(RR): Contain the name-resolution information. This includes: 
  * Name (Fully-qualified Domain Name (FQDN))
  * Type (The type of record)
  * TTL 
  * Value (What the FQDN resolves to -- either an IP or other FQDN) 

Common Record Types
* Type A: hostname-to-IP address mapping
  * Type AAAA: IPv6 hostname-to-IP address mapping
* Type NS: Name is the domain (champlain.edu), and the value is the hostname of the authoritative name server). Can be used as a routing function for queries. 
* Type CNAME: Name is the alias name (www.champlain.edu), value is the canonical name (servereast.backup2.amazoneast.com). 
* Type MX: Provides name of the mail server associated with a given domain name 

***

DNS has two methods of resolution: `Iterative and Recursive`

_**Iterative Resolution:**_ 

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/2efb6cee-59a6-4811-acc1-c9a979d8c554)

**_Recursive Resolution:_** 

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/97c8028e-6d6c-423e-a86d-dd08fd4a87f4)
* Not all servers support recursion. Typically, local DNS servers will support recursion only for clients on its local network. 

Open Resolvers and Amplification Attacks: 
* If a DNS Server Supports Recursion to the outside world, it si known as Open Resolver
  - This can be used is DDoS attacks
  - DNS uses UDP, so source address of requests can be spoofed. The spoofed requests use a victims IP address, all answers are sent to the victim from the attacker. 

# DNS Headers Video

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/bee11511-3536-4efd-8d41-4a6c9d5f4e73)
* Identifier (ID Number): Associates DNS Queries and Responses 
* Flags and Codes
  - QR: Query or Response
  - AA: Are the answers from the 'Authoritative Server' for that domain
  - AD: The Client prefers recursion
  - RD: Server supports recursion

WireShark Example:

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/0dc3b5f6-dea5-4f16-b4af-672b37542ad5)
1. Using UDP Port 53
2. Standard Query: Recursion Desired
3. Asking one question: What is the A record (Type A) of wireshark.org? 

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/4279cac7-f348-4fe0-a711-de7b1b2fe85b)
1. DNS ID # --> Matches Query
2. Query Response
   - Recursion was desired and available
   - Not the Authoritative Name Server
3. An Answer to the Question

_**DNS Caching**_ is done via TTL value in the packets. It is the number of seconds that a record should be stored. 
* The TTL tells the recursive server or local resolver how long it should keep said record in its cahce