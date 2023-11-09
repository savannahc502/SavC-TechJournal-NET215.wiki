# Lab 11-1: DNS Decode

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/45bdb1f6-95df-406f-956b-423b2327fa78)
* Client UDP: 49905
* UDP Name Server: 53
  - 4.2.2.1
* DNS Flag Set to One: Recursion Desired
* DNS Record type A, Code 1 is being queried for

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/bfe7d981-f382-4b63-8f22-42401d363cc6)
* Answers returned is 5
* The local name server should cache the IPs for microsoft.com for 302 seconds
* Recursive query was requested and offered. 

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/ba391fb6-55ac-4c2f-9ca7-adca7719e8c0)
* Where to find the DNS ID Number (Transaction ID) --> will be same for both query and response

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/13d95b0f-7ce2-405f-b656-4835d8f9bcc0)
* Queries can be for things other than A record

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/55d05ab6-e227-44bc-89a5-ecc853e414f8)
* Sometimes no DNS record will be found

# LAB 11-2: DNS and NSLOOKUP

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/6bda022c-9adb-4f86-8a96-9c7e3b7a471f)
* `nslookup` can be a simple command to query a name server 
* nslookup also has an interactive mode. Just type "nslookup" and hit enter. 
* In interactive mode, you can set specific parameters - like the type of Resource Records you want to query (the default are A records).
  * This is done through the "set type=" syntax 
    * for example, `set type=ns`
* Just enter a period "." in the terminal. This will show you all of the ROOT Zone servers
  * Enter the code for any TLD (Top-Level-Domain) (e.g. edu) with a period after the code (for example, "com." or "edu.") > That will give you the TLD servers for that TLD
> The example above shows this with the TLD of rugby

***

_**MX Records**_
* MX Records are the Resource records that provide the hostname of the mail servers for a domain. 
  * Whatever comes after the @, has to ultimately resolve to an IP address of a mail server
  * `set type=mx`
  * `Don’t forget the trailing period`

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/bd222d64-d0db-45ee-854a-e6bde1d966b1)

**_Querying Specific DNS Servers_**
* It is possible to use nslookup to query DNS servers other than your local one
  * Type "server 8.8.8.8"  (no ='s sign") > this will allow you to query Google's Public DNS
    * Try some resolutions, and you should see that 8.8.8.8 is the responding server

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/1ae845c4-c04f-4dda-b61c-a0c2ce5689ae)


_**Using "Quad 9" DNS**_
* Quad9 is a free, public, recursive DNS server that blocks against known malicious domains
* Run through a non-profit and no personal information is collected
* Malicious domains are continually updated based on malware analysis, compromised web servers, phishing and malware download sites...

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/b39ebf41-3b8b-4fc8-afc8-4f8aa6006042)

* Use nslookup and set your query to use the 9.9.9.9 server
* Now, try and resolve isitblocked.org again - it should come back as "Non-Existent

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/ebbcf49e-2edb-4250-943a-1cbd88737ff0)


# LAB 11-3: VLANS in Packet Tracer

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
