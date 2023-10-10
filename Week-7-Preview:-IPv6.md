Information on this page may be paraphrased or copied from Champlain College materials. Avoid coping as you may be committing plagiarism. This is for note-taking and academic purposes only.

*** 

## IPv6 Intro Video

Limitations of IPv4 and the Need for IPv6
* IPv4's 32-bit addresses cannot scale to the current size of the internet. The IANA has already distributed all of the possible IPv4 addresses. 
  - IPv5 was skipped because it was originally developed as a streaming protocol and still contained 32 bits (`IP exhaustion was still an issue`). 
* IPv6 and IPv4 Shared Features: 
  - Connectionless, not bound to a route
  - Header contains the maximum number of hops the datagram can take before being discarded

Unique IPv6 Features
* Address size is `128 bits` instead of 32 bits
* Header Format has been completely changed (more later in notes) 
* Extension Headers 
  - IPv4 included fields in the header to handle specific issues that occur during internet traffic. 
  - IPv6 uses a standard header and deals with any option IP protocol data traffic via extension headers. 

IPv4 vs. IPv6 Comarison Chart: 

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/aa434c27-ffe3-4f2e-821f-3eaf36f5d230)
* Although IPv6 is twice as large as IPv4 headers, the IPv6 base header contains fewer fields. 
  - IPv6 is always 40 bytes, and IPv4 has a minimum of 20 bytes (can be 60 bytes). 

* IPv6 Header Descriptions:
  - Vers: Version 6 (IPv6)
  - Traffic Class: Specifies the traffic class, known as the `differentiated services` that the packet may need
    - Ex: Interactive traffic like keystrokes may need low latency 
  - Payload Length: IPv6's version of IPv4's Packet Length field 
  - Hop Limit: IPv6's version of IPv4's TTL field 
  - Flow Label: associates datagram with a particular path
  - Next Header: Specifies the type of information that follows the current header 
    - If an extension header: next header specifies the type of extension header
    - If no extension header: next header specifies the next protocol (ICMP, UDP...) 

IPv6 Packet Formats:
* IPv6 Packets: contain a `fixed 40-byte base header`, option extension headers, and the payload
  - All encapsulated within a data link layer frame
* IPv6 Header: using the fixed 40-byte base reduces processing time at the destination. 

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/a9b21949-90b0-474e-884b-6c0d848f177f)


## NAT Intro Video

IPv4 Exhaustion and Private IP Ranges
* All IPv4 addresses have been assigned by the IANA
* Organizations will use `Private IP Ranges` for Internal Systems (not routable on internet)
  - 10.0.0.0/8
  - 172.16.0.0/12
  - 192.168.0.0/16
    - NAT (Network Address Translation) allows private IP addresses to communicate with the internet.

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/408d0d04-6f3a-4b49-a5ae-aa357eb8e9d4)
* `Network Address Translation (NAT)`: Remapping one IP address network into another by modifying network address information in the IP datagram packet headers while they are in transit across a routing device. 
  - Clients make connections outbound. The NAT-Enabled router has to translate the private IP address from the internal network to the public IP address it is being translated into. 
    - The Router will also keep track of those translations in a `NAT Table`
    - Allows clients to "share" public IP addresses 

Overall: NAT allows the use of private IP addresses on internal networks and sharing publicly routable addresses (which are limited) on the internet. 
* NAT can provide some security because hosts using private IPs cannot typically be accessed from outside/inbound requests. 

## PAT Intro Video

IP Masquerading:
* The private source IP address that is changed into a public IP address as the "new" source address of the outgoing IP packet. 
  - Common on client networks (outbound connections, no servers that need to be accessed from the internet)
* Clients inside the network can communicate outbound, but communication initiated outside the network is not allowed (like browsing a locally hosted server). 
* Tables are kept in the router to keep track of the masked IPs

`Port Address Translation (PAT)` in Servicing NAT: 
* PAT allows aids in NAT by permitting multiple devices on a LAN to be mapped to one public IP address
  - NAT may be implemented in different ways, but this is most common. 
* `PAT uses the source TCP port as a way to keep track of different sessions using the same public IP`. This is kept track in a `NAT Translation Table`. An example of such a table is below. 

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/fd4e0034-7878-4fc2-997a-ad3c5afa742f)

Key Takeaways/Overview:
* NAT allows private IPs to use the same public IP 
* NAT will rewrite the Layer 2 header of each packet (just like normal routing). 
  - It will also rewrite the Layer 3 header with a new source IP address. This is why a table is needed to keep track of NAT translation, most commonly being port numbers with PAT. 


## IPv6 Notation and Subnetting Video



## IPv6 SLAAC Video

## Standout Information from Week 7 Preview Quiz


