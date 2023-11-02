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

# VLAN Tagging Video

# DNS Intro Video

# DNS Records Resolution Video

# DNS Headers Video