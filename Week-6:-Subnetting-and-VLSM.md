Information on this page may be paraphrased or copied from Champlain College materials. Avoid coping as you may be committing plagiarism. This is for note-taking and academic purposes only.

*** 

# Lab 6-1: Subnetting Enterprise Activity

Were were given the following information and asked to fill out a subnetting table: 
* 10.18.0.0/16 Network
* Main Hospital = 700 hosts
* Patient Wireless = 650 hosts
* Community Health Center = 300 hosts
* Outpatient Clinic = 180 hosts
* Rural Clinic North = 50 hosts
* Rural Clinic South = 50 hosts

Solved it in the following order according to the chart (went over in class): 

| Location | CIDR | Mask | Network Address | First Usable IP | Last Usable IP | 
| -------- | ---- | ---- | --------------- | --------------- | -------------- | 
| M. Hospital | /22 | 255.255.252.0 | 10.18.0.0 | 10.18.0.1 | 10.18.3.254 | 
| P. Wireless | /22 | 255.255.252.0 | 10.18.4.0 | 10.18.4.1 | 10.18.7.254 | 
| C. Health Center | /23 | 255.255.254.0 | 10.18.8.0 | 10.18.8.1 | 10.18.9.254 | 
| O.P. Clinic | /24 | 255.255.255.0 | 10.18.10.0 | 10.18.10.1 | 10.18.10.254 | 
| R.C. North | /26 | 255.255.255.192 | 10.18.11.0 | 10.18.11.1 | 10.18.11.62 | 
| R.C. South | /26 | 255.255.255.192 | 10.18.11.64 | 10.18.11.65 | 10.18.11.126 | 

Utilize the Notes Here for VLSM: 
* https://github.com/savannahc502/SavC-TechJournal-NET215/wiki/Week-6-Preview%3A-Subnetting-and-VLSM#week-6-preview-quiz-notes 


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
