# LAB 11-3: VLANS in Packet Tracer

[Notes on VLANs](https://github.com/savannahc502/SavC-TechJournal-NET215/wiki/Week-11-Preview%3A-DNS-and-VLANS#configuring-vlans-video)

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/fab45ae1-8fdf-4c22-8be3-f2bbb918c158)
* Given a starter packet tracer file > In this scenario, the VLANS are for physically distinct units that are separated and housed in various office areas within an organization. 3 VLANs are already created with nodes addressed.

_**Continuing the Configuration**_: 

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/4e630b2b-dba8-424e-b414-fef1b730282b)
* Configuring the VLAN 30 on the Central Switch via the GUI Config Tab. The equivalent IOS commands: 
```
enable
configure terminal
vlan 30
name Admin
```

***

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/d949f0b8-e1d0-4934-8525-d7a0b6bb4441)
* Configuring the VLAN 30 Admin on FA0/15 port 
```
end
from Switch(config) > interface FastEthernet0/15
switchport mode access
switchport access vlan 30
```

***

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/6c8d7fbc-d1a2-4df3-93b3-158e587bf4a6)
* Use a crossover cable and connect from Admin port 24 to Central switch port 15 (the one we just configured) 

***

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/1a04ace1-d57e-413b-86b1-ffec91ca34c5)
* Add two PCs > Configure their gateway address,  IP addresses, and netmask based on the data in the upper left corner > Careful, the netmask is not 255.255.255.0 > Connect the PC's to the Admin switch
* Use ping to check connectivity within vlans and between vlans > Nodes in the same vlan should be able to communicate with each other > Nodes on different vlans should not.
  - Default gateway for Admin is 216.93.140.193? 

*** 

_**Part 2 of Lab: New Packet Tracer Lab**_

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/d6f74f7b-6409-4d27-ad69-c3dc8df97b0a)
* Given a starter packet tracer file > In this scenario, the VLANS exist in the same geographic location aka people in the same building are on different VLANs. 
* Facutly to faculty and student to student PCs pings are successful because `systems on the same VLAN can ping each other even if they are on different switches`. 
  - This is because all of the switches have VLANs 30 (faculty) and 40 (student) defined and the switches are connected via `trunk` ports

*** 

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/d5789a7e-f6b8-41d9-bd0c-01ae547b79c2)
* Take note of the VLAN database of the Joyce Switch 
  - 30 faculty
  - 40 student
  - 60 clubs
* FastEthernet 0/23 is a Trunk port and is supporting all the VLANs
> Use the above information and configure the switch for Foster Hall so it will accommodate the student and faculty PC's. 

_**Configuring the Foster Hall Switch**_

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/89c0ffc8-7a35-4d49-9895-48b282c89a8f)
* Configure the VLAN database
```
enable
vlan 30
name faculty
vlan 40
name student
vlan 60
name clubs
```

***

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/521be278-2ed7-47b2-97ea-ad578ce07617)
* Check for trunk ports and all VLANs selected on the fast ethernet connections for the PCs on the Switch 
* Configure the switch port on Central Switch that is connected to Foster as a trunk port
* Finally, add the proper IP configuration to the Foster student and faculty PC's
* Foster PC's should now be able to ping other PC's on the same VLAN