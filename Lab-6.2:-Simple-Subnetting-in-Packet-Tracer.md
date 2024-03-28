Information on this page may be paraphrased or copied from Champlain College materials. Avoid coping as you may be committing plagiarism. This is for note-taking and academic purposes only.

*** 

# Lab 6-2: Simple Subnetting in Packet Tracer

The [Week 4 Labs](https://github.com/savannahc502/SavC-TechJournal-NET215/wiki/Week-4%3A-Layer-3-IP-Addressing-and-Headers#lab-4-3-packet-tracer---2-router-lab) asked us to create three networks. This lab asks us to subnet the existing 30.30.30.0/24 network into two /25 networks. 

The final product is below: 
![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/9e427d1d-0fca-45c1-8c74-51521580bd0e)

What is needed to accomplish this: 
* Add a new switch (Switch 3) and two PCs (PC7 and PC8)
* Update the subnet mask on PC5 and PC6 to 255.255.255.128
* Update the subnet mask of Fa0/0 on Router 1 to 255.255.255.128
* Configure the Fa0/1 interface on Router 1 to be the default gateway for the new subnet
* Connect Switch 3 to the Fa0/1 interface on Router 1
* Configure the IP Address, Subnet Mask, and Gateway on PC7 and PC8

Deliverables: 

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/de45ae94-a5fc-4779-863a-95699222e1d3)
* This screenshot shows that the 30.0.0.0/25 network has been subnetted into two different ethernets on router 1.

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/d0edbc13-623b-4481-9464-14396b48b581)
* This shows the configurations of PC8, which match the new /25 subnet (255.255.255.128). 

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/cb289d3b-ac3c-493b-9eab-6affeee96723)
* Pinging between PC8 and PC1 works, demonstrating proper configurations since the 10.10.10.0/24 network can communicate with the 30.30.30.128/25 subnetwork. 
