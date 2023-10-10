Information on this page may be paraphrased or copied from Champlain College materials. Avoid coping as you may be committing plagiarism. This is for note-taking and academic purposes only.

*** 

## ARP Intro Video

**Layer 2 (Data Link) Addresses**
* MAC (Media Access Control) Addresses, assigned by the NIC
* Local transmissions between hardware devices that are able to communicate directly

**Layer 3 (Network) Addresses** 
* Allows for indirectly connected devices to communicate (on different networks), like IP addresses. 

**Need for Address Resolution**
* When a request is sent using IP, it sends one hop at a time between one `physical network` to the next.
* Each hop, a transmission occurs at the physical and data link layers using MAC addresses. 
* This keeps happening until the request reaches the router nearest the destination and uses the MAC address.

**Address Resolution**
* `Address Resolution`: Translating an IP address to the matching hardware address. An IP address is `resolved` when matched to the right MAC address. 
* Address Resolution is local to a network 
* ARP (Address Resolution Protocol) encodes an IP address of the intended recipient in a broadcast message for the entire local network to allow the recipient to respond with its MAC address. 
> FF:FF:FF:FF:FF:FF for the Ethernet broadcasts and 255.255.255.255 for the IP broadcasts 

> When the broadcast is sent, the target MAC will be all zeros, and the Broadcast MAC will be all Fs.
 
> MAC Addresses are always 6 bytes (48bits) in length, and IP addresses are 4 bytes (32bits). 

> 8 bits make up 1 byte. All hexadecimal characters represent 4 bits, so two hexadecimal characters are 1 byte.

**ARP Order of Request**
1. ARP begins when a source device needs to send a message to another IP address. 
2. Must decide if the destination device is on the local or distant network. 
3. If local, broadcast occurs asking for destination MAC using the IP address. 
4. If distant, broadcast occurs asking for MAC of default gateway's/router's IP. 

## ARP Format Video

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/15cde79c-51cd-42e5-be6e-9aa8b944a99b)
* Hardware Address Type: 16-bit field, specifies hardware address (1 = Ethernet) 
* Protocol Address Type: 16-bit field, specifies type of protocol address (0x0800 for IPv4). 
* HADDR LEN: Hardware address length, 8-bit, specifies size of hardware address in bytes (MAC address is 6 bytes)
* PADDR LEN: Protocol Address length, 8-bit, specifies size of protocol address (IP address is 4 bytes)
* Operation: 16-bit, specifies request (1) or response (2)

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/e25e8803-1af8-43c1-a20d-628931dbdcc4)

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/d0c53990-46a0-4856-8e1f-51a493b427cc)

## ARP Caching Video
* ARP is effective but not efficient: causes bandwidth issues (bogging network), performance (CPU use for broadcasting). 
> Three frames traverse the network for every ARP sent (request, response, data). 
* Solution to the efficiency issues of ARP is `ARP Caching`
* ARP software on the OS of most devices will create an ARP table from a response to be used for later packets, and ARP checks this table before sending a broadcast. 
* ARP cache on Windows OS can be checked use `arp -a` command 

## ARP Spoofing Video
* Why is this bad? Bypassing MAC-based network access controls, impersonating another system, denial of service, and traffic redirection. 

* `ARP Spoofing` is when an actor sends a fake ARP request over a LAN, linking the MAC address of the device they are using to a legitimate LAN IP address of a device on the system. 
> Only occurs on layer two since this occurs at the LAN level 

> ARP spoofing does not require the attacker to change their MAC, but rather associate their MAC with a valid LAN IP address of the LAN they are infiltrating. 

* The actor will eavsedrop on an ARP request and respond multiple times with gratuitous ARP, thus overwhelming the actual ARP response. 
* `Gratuitous ARP` is an ARP response that did not have an original request. Used legitametly when a device on the system changes MAC or IP addresses, but can manipulated in spoofing attacks. 

## ARP Spoofing Prevention Video
* Layer 2 switches should use a table of MAC addresses with physical port mappings. Thus, with static mapping, an IP address can be associated to a MAC address on a specific port. Anything abnormal would be seen as spoofing. 
* `Dynamic ARP Inspection (DAI)` uses the DHCP service to listen on the dynamic assignments of IP address to hosts, building a database of MACs, IPs, and physical ports. DAI will compare ARP packets to the current DHCP database. 

## Ethernet Video
* Talking about the communications protocol, not the cabling. 
* `Ethernet Protocol` works by using one communication since, if two computers send at the same time there is a collision. 
* Ethernet Protocols require two network nodes to have the source and destination address, and an idea of what to do with the data that is sent. This information is contained in the `Ethernet Header`. 
* `Frame Format` is the term used to describe how a packet is organized. 

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/3c4e851f-207c-4cd6-8f72-6f25e5c68351)

* The addresses used in a Ethernet Header are MAC addresses. 6 bytes in hexadecimal form (BB-01-AC-LK-09-89). 
* First three bytes are the manufacturer address (OUI) and the last three are the device/vendor unique address assigned by the manufacturer. 
* `Organizational Unique Organizer (OUI)` = the first 24 bits/3bytes of a MAC address for a network-connected device, which indicate the specific vendor for that device. The IEEE assigns OUIs to vendors.
* The `Type Field` in an ethernet frame and MAC Header indicates what protocol to use. 

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/4fa40be2-866c-4589-871e-7ac0145dd4ba)
 
* The values for the ethernet type field are as follows below, with IPv$, IPv6, and ARP being most common.

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/44c5db8b-dff3-433a-af95-1f7618913cab)
 