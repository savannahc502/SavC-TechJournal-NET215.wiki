# Lab 10-2 DHCP Decode 

Summary: This lab had us answer some simple questions about the information from two different DORA captures in order to get used to the DHCP Initilization Process in WireShark. 

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/718d761b-e2d4-417a-9478-fb6ea2a28f2b)
* Notice that the Layer 2 Destination Address is ff:ff:ff:ff:ff:ff 
* Notice that the Layer 3 Source IP is 0.0.0.0 and the Destination is 255.255.255.255
* Source UDP Port is 68, Destination UDP Port is 67
* In the offer packet, exhapnd the DHCP Header and look through the options to see the configuration offer for the requesting device
