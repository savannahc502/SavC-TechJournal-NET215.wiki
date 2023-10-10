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

## PAT Intro Video

## IPv6 SLAAC Video

## IPv6 Notation and Subnetting Video

## Standout Information from Week 7 Preview Quiz


