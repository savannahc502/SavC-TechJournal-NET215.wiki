## Subnetting Intro Video

## Classful Addressing Video

## Creating Subnets with VLSM Video

## Week 6 Preview Quiz Notes

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/4f0ddd57-cb88-4fb1-9e79-6baa28e114f6)


![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/2cd930ff-22c1-4c8d-8d23-9e064568ea0c)

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/32d3ecf9-b120-4aa9-a6ff-652b92510949)

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/f8c4e1c1-7857-480b-812e-3d487bb6de68)

### Helpful Subnetting Links
* [IP Calculator](https://jodies.de/ipcalc)
* [VLSM Calculator](https://subnettingpractice.com/vlsm.html)
* [CIDR Conversion](https://techlibrary.hpe.com/docs/otlink-wo/CIDR-Conversion-Table.html)
* [Available Hosts per Subnet](https://www.finseth.com/parts/address.php)
* [Lab 7-1 Subnetting Chart from NET-150](https://docs.google.com/spreadsheets)
* [NET-150 GitHub Notes IP Addressing](https://github.com/savannahc502/SavC-TechJournal-FirstYear/wiki/NET-150_SP23#week-6-ip-addressing)
* [NET-150 GitHub Notes Basic Subnetting](https://github.com/savannahc502/SavC-TechJournal-FirstYear/wiki/NET-150_SP23#week-7-basic-subnetting)

### How to Implement VLSM Subnetting: 

How to Implement VLSM Subnetting:
* In a routing table, arrange the networks from largest to smallest number of hosts needed.
  - Subnet the largest LAN first using the closest number of hosts a CIDR provides (for example, if you need 59 hosts you will use CIDR /26 because it provides 64 hosts in 4 subnets).
  - Build the largest LAN's information including network address, subnet mask, CIDR, first and last usable hosts, and broadcast ID.
* Assign the CIDR to the other networks and build up the network addresses. Remember that each subnet has 256 addresses, from .0-.255
  - This means you'll often see the last usable host end in .254, unless your CIDR delegates less than 256 addresses. 
  - The first address is the network address, and the last is the broadcast address.
* Don't forget to include the networks between routers, as they need their own IP addresses.
