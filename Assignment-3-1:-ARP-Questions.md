_The TCP/IP Guide by Charles M. Kozierok, Chapter 5: General OSI Reference Model Issues and Concepts_

Notes on Chapter 13, Sections _Address Resolution Concepts and Issues_ and _TCP/IP Address Resolution Protocol_.

[Link to Champlain College Book Library](http://library.champlain.edu/search~S0?/XTCP%2FIP+Guide&SORT=D/XTCP%2FIP+Guide&SORT=D&SUBKEY=TCP%2FIP+Guide/1%2C172%2C172%2CB/frameset&FF=XTCP%2FIP+Guide&SORT=D&1%2C1%2C)

***

# Address Resolution Concepts and Issues

* MAC addresses are used for **_local_** transmissions between hardware devices that can communicate directly, assigned by the NIC
* ARP is a part of the TCP/IP Protocol 
* ARP belongs in layer2/3 (data link and network) of the OSI model 
* "The layer 2 addresses (such as IEEE 802 MAC addresses) are used for local transmissions between hardware devices that can communicate directly. They are used to implement basic local area network (LAN), wireless LAN (WLAN), and wide area network (WAN) technologies. In contrast, layer 3 addresses (most commonly, IP addresses) are used in internetworking to create the equivalent of a massive virtual network at the network layer." 

> "Address resolution is required because internetworked devices communicate logically using layer 3 addresses, but the actual transmissions between devices take place using layer 2 (hardware) addresses."

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/f6eda32f-bbfe-4156-8e95-986ea05bcdbf)

* "Address resolution can be accomplished in two basic ways: `direct [static] mapping and dynamic resolution.`"
* "When the layer 2 address is smaller than the layer 3 address, it is possible to define a direct mapping between them so that the hardware address can be determined directly from the network layer address. This makes address resolution extremely simple, but reduces flexibility in how addresses are assigned."

> "In the direct mapping technique, a formula is used to map the higher-layer address into the lower-layer address."
> Direct mapping is not efficient when the hardware address size exceeds the network layer address size. 

**_Dynamic Addressing Limo Analogy_**

The ARP cache table is both static and dynamic -- it can be manually updated, but the protocol itself is a dynamic address resolution. The Limo Driver analogy helps to explain how dynamic addressing works. A limo driver knows who they are picking up and they hold up a sign with the riders name, however they do not know the rider's face until they meet and great each other. This is similar to dynamic addressing -- ARP will send a broadcast to the network (like the limo sign) with an IP address (the rider's name). The broadcast will only be received by the device who currently owns the IP address (only the rider will approach the sign), and the device will respond with it's MAC address (the rider will great the driver, and the driver will see their face). Vroom vroom. 

> Enchance Dynamic Addressing with caching mechanism (otherwise, broadcasts would clog up bandwidth). 

# TCP/IP Address Resolution Protocol (ARP)


