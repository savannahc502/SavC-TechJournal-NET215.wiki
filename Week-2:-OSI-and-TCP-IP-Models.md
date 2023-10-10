Information on this page may be paraphrased or copied from Champlain College materials. Avoid coping as you may be committing plagiarism. This is for note-taking and academic purposes only.

*** 

# **Lab 2-1: OSI Observation Capture**

**Instructions**: Use Wireshark to capture basic packet transfer and examine it with the OSI model. 

**I. Observe a simple capture - Ping the Default Gateway**

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/3d6098ac-9f25-46f3-b36b-f725e2dd2a14)

Run `ipconfig /all` to get the default gateway address of 192.168.3.250. 

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/bec367b6-11a2-4ae5-b676-402c87078637)

Ping the default gateway while simultaneously running a Wireshark capture of the ethernet interface. 

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/88ca9c0b-5c50-4540-83d2-aa4cb651ac03)

The pink highlights in the Wireshark capture above show the ICMP ping request going through four times for the four packets that were sent and received. Open the Ethernet II header to see the source and destination MAC addresses. 
* ICMP Ping Request Source MAC Address: 48:21:0b:33:57:a8
* ICMP Ping Request Destination MAC Address: d0:81:c5:23:bd:80
* ICMP Ping Response Source MAC Address: d0:81:c5:23:bd:80
* ICMP Ping Response Destination MAC Address: 48:21:0b:33:57:a8
> Using the information above, the source MAC address would be the same as my workstation’s `NIC (Network Interface Controller)` MAC address. The NIC of a device assigns the MAC address, and since my workstation was sending the packet out to the gateway, its NIC MAC is 48:21:0b:33:57:a8. Conversely, the Default Gateway Router Interface’s NIC MAC is  d0:81:c5:23:bd:80. 

*** 

**II. Observe a simple capture - Ping other LAN  IP addresses**

Next ping IP address 176.32.103.205, which is outside of the network. In this instance, the source MAC address is 48:21:0b:33:57:a8 (my workstation again) and the destination is d0:81:c5:23:bd:80. 
> We cannot tell what the MAC address of 176.32.103.205 is because it is not on the LAN.

Next ping IP address of neighbor, 192.168.3.118. 
* ICMP Ping Request Source MAC Address: 48:21:0b:33:57:a8 (my workstation again)
* ICMP Ping Request Destination MAC Address: 48:21:0b:33:5e:a7

> The MAC address of my neighbor’s PC is 48:21:0b:33:5e:a7, because that is the destination MAC address of the capture. The ping did not fail because their workstation is powered on. 

*** 

**III. Review the packet headers and relate to the OSI reference model**

Information from David Ginter on Champlain College's Canvas:
* Frame n: This provides general info on the packet
* Ethernet: This contains the decode of the bits in the Ethernet Header (Layer 2)
* Internet Protocol Version 4: Contains the decode of the IP v4 Header (Layer 3)
* Internet Control Message Protocol: Contains the decode of the ICMP Header

Answer the following questions about an ICMP Ping Request Packet:

"Identify the field in the Ethernet header that indicates the next layer's header": 

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/9a8d6694-e878-4d76-93c8-72bd47954bfe)

"Identify the field in the IPv4 header that indicates the next layer's header":

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/dde2d57f-2422-496c-9798-a56dab000154)

"Look at the very first 6 bytes in the packet- what is the purpose/role of those bytes?"

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/53529332-0de1-47b8-9a29-30b857ae0beb)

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
