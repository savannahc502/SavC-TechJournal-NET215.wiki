# Lab 7-1: NAT in Packet Tracer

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
* Simulation mode of an ICMP Packet traveling from Skiff 3 Workstation to the Burlington Telecom Server. 


![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/4679593d-0b28-4cd8-8463-e03a5eb8b06e)
