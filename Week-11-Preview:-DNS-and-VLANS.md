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


# DNS Records Resolution Video

# DNS Headers Video