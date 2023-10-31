# Lab 10-1 UDP Traffic Capture
_**Objective**_: "Analyze traffic captures to decode UDP headers and observe UDP network communications."

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/dae19bbe-ece4-4c78-8a19-688b18399494)
* Performed `nslookup` on www.nhregister.com
* Filtered Wireshark with `udp`
* Screenshot of the `nslookup` request
* Notice the UDP header lists a source port of 59159 and destination port of 53 

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/d29558de-8b9f-4635-9157-b1f1f1c3b6c9)
* Performed `ipconfig /renew`
* Filtered Wireshark for `dhcp`
* Screenshot of the DHCP Request that occurs after a renewal request
* Notice the UDP header lists a source port of 68 and destination port 67

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/2c0b07d9-6b14-47c4-94b2-0017c87c10ab)
* `w32tm /stripchart /computer:time.nist.gov /samples:5`
* This command will compare (stripchart) your workstation's time with that of the NIST server 5 (samples) times

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/64496c0c-f8d9-414b-877e-ae8926cd12be)
* NTP (Network Time Protocol Packets)
  - NTP is another example of a "request/response" protocol using the low overhead of UDP
* You can see the five samples above
* Notice the UDP header lists a source port of 63883 and destination port 123
    

# Lab 10-2 DHCP Decode 

Summary: This lab had us answer some simple questions about the information from two different DORA captures in order to get used to the DHCP Initilization Process in WireShark. 

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/718d761b-e2d4-417a-9478-fb6ea2a28f2b)
* Notice that the Layer 2 Destination Address is ff:ff:ff:ff:ff:ff 
* Notice that the Layer 3 Source IP is 0.0.0.0 and the Destination is 255.255.255.255
* Source UDP Port is 68, Destination UDP Port is 67
* In the offer packet, expand the DHCP Header and look through the options to see the configuration offer for the requesting device
