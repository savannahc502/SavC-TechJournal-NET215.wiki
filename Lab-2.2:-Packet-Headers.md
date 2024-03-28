Information on this page may be paraphrased or copied from Champlain College materials. Avoid coping as you may be committing plagiarism. This is for note-taking and academic purposes only.

*** 
# **Lab 2-2: Packet Headers**

Instructions: Observe the OSI model using a Wireshark Packet.

`_Wireshark Capture tcipg.pcapng:_`

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/f56a18d1-d691-4d88-b6c5-170e34bf82d9)
* Open the Wireshark packet and notice the singular packet, as shown above: 

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/72b46c46-af58-4432-aa88-d7318d30d8e6)
* Notice the raw bytes of the packets, which are shown in the bottom-most window of Wireshark.
* When you click on one of the headers, it will highlight the raw bytes that pertain to that header in the packet. 

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/40543733-43fd-44e8-a653-91e1d20a212c)

* Click on the Ethernet II header to highlight the bytes. 

**How many bytes are included in the Ethernet header?:** 14 bytes

> 8 bits make up 1 byte. All hexadecimal characters represent 4 bits, so two hexadecimal characters are 1 byte. Since there are 14 sets of two hexadecimal characters, the Ethernet II header contains 14 bytes.
 
**Which bytes represent the destination MAC? Which bytes represent the source MAC?:** 
* The first six bytes represent the destination MAC (84 17 ef eb d1 bb)
* The six bytes after that represent the source MAC (28 3a 4d 84 e1 7f).  

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/28c93eea-ea8d-44a6-96c5-68d9272f880e)
* Click on the Internet Protocol Version 4 header in the middle window, as shown above. **How many bytes are included in this header?:** 20 bytes 

**Why is the packet's Ethernet header the first bytes we see in the packet?** This is because a connection must first be established when a packet is being sent. The addresses of the source and destination must be known first before data can be transmitted between the two locations. 

`_Wireshark Capture switch_ping.pcapng:_`

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/510da631-f356-4abd-b078-4750d9383d17)

**How many bytes are included in the Ethernet header of the ARP response packet (the second one in the capture)? How many are included in the Ethernet footer (i.e. padding) of this packet?** 
* 32 bytes are in the Ethernet II header total of the ARP response packet. The beginning part of the Ethernet header has 14 bytes, and the footer/padding makes up the 18 other bytes. 

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/c5577975-50f5-48be-87c3-9791ce36a7db)

**Why is there a footer/padding included in the response packet?** (Hint: Check out the 'ARP Request' section at https://www.practicalnetworking.net/series/arp/traditional-arp/). 
* ARP requests and responses only take up 46 bytes of data. However, the minimum size for a packet is 64 bytes. So, the ARP adds on the padding to fill in the extra space it does not use. 