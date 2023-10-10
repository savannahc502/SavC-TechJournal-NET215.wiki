# Lab 7-1: NAT in Packet Tracer

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/4679593d-0b28-4cd8-8463-e03a5eb8b06e)

### Commands to Configure NAT on a Router in Packet Tracer: 
* `ip nat pool champ 216.93.144.10 216.93.144.10 netmask 255.255.255.0`
  - Run from Router(config) > `enable` to get to Router# > `config t` to get to Router(config)
  - This is asking to create an address pool called "champ" for the public IP address of 216.93.144.10. You can do a range, but in this instance we are using PAT. 
* `access-list 1 permit 192.168.0.0 0.0.255.255` 
  - Run from Router(config)
  - Creates an access list called 1 that defines which internal IPs can use the Public IP pool champ.
    - Allowing both Skiff and Foster  
  - Uses wildcard Subnet Mask 0.0.255.255
* `ip nat inside source list 1 pool champ overload`
  - Run from Router(config)
  - Allows the access list 1 to use the pool champ Public IP address
  - Overload states that the IP can be used for many clients 

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/cbaf3d10-7fb4-420e-ba6e-c1b2e6071ea4)
* Went back to Router# after and ran `copy run start`

### Capturing ICMP Packets to Examine NAT: 

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/cec27492-6f13-4beb-abe3-df77a5c8a1e0)
* Simulation mode of an ICMP Packet traveling from Skiff 3 Workstation to the Burlington Telecom Server (used the filters to only have ICMP sent). 

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/d1473c98-9873-4841-b51a-64739bada2cf)
* Sent a packet from Skiff Workstation 3 to the Burlington Telecom Server in Simulation mode, watching ICMP messages. This is the packet that is from Skiff 3 at Skiff 3 (before the packet leaves the PC). The source IP is 192.168.1.10. 

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/f5b695a9-4677-4def-ab95-fdf362abd7c0)
* This is the packet that is from Skiff 3 at cyber.local router. The source IP address in the out layers has changed to 216.93.144.10. This is NAT at work. 

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/0b648684-9e3a-4a7d-b8b8-cd3755bd7bd5)
* This is the packet that is from the Burlington Telecom server at the cyber.local router – so this is the packet coming back from the server after it was received. The destination in the inbound is 216.93.144.10, but then changes to 192.168.1.10 (the local PC address). This is the NAT translation working. 

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/39d4e4b7-6ce5-4e4f-8a85-d7a63f515a8e)
* After running sh ip nat translations on the cyber.local router, we can see the NAT table after using four PCs to navigate to 104.27.144.81 in a browser. This shows that the inside (local) IPs are different from the outside IPs. This is because of the NAT translation that allows private IP addresses to share the same public IP address. 

