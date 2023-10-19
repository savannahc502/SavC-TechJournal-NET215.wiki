# Lab 8-1: IPv6 Lab

Summary: In this lab we examined two Wireshark packets: one that we used to compare ICMP and ICMPv6, and one that we used to examine TCP. 

Notes from the Lab:
* When the MAC source address is the same, we know the packet was sent from the same device. Therefore, we can compare the IPv4 and IPv6 addresses for the same machine. In this lab, the IPv4 address was 192.168.2.9 and the IPv6 address was 2601:190:4300:3fa:4a0e:a973:2609:d295. 
* Create a filter to see ICMP and ICMPv6 traffic: `icmp || icmpv6`
  * Length of IPv4 ICMP Ping Packet: 74 bytes
  * Length of ICMPv6 Ping Packet: 94 bytes
    * Not all ICMPv6 are pings! Only those with Echo Request or Response as type
    * Some ICMPv6 packets will be longer due to IP extension headers
    * Typical IPv6 header is 20 bytes larger than the IPv4 header
* Next Header Field for ICMPv6 > Hop-by-Hop Option (0) > within the header, matching section > Content = ICMPv6 (58)
* ICMPv6 Type Code for a Ping Request: 128
* ICMPv6 Type Code for a Ping Reply: 129
* ARP is not part of IPv6 -- that has been built into ICMPv6 as "Neighbor Discovery" which comes in two parts: Neighbor Solicitation (135) and Neighbor advertisement (136)
* Compare the Hop Limit field in IPv6 headers of TCP/TLS of two neighboring frames to determine routers between server and client: For example, in a capture file that held a conversation from a IPv6 based web conversation between client and server, the Frame 1 had 64 Hop limit and the Frame 2 had 58 hop limit -- 6 routers. 
* Payload length in an IPv6 header includes both the TCP header and the data

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/20f3d030-8189-4b1f-9a76-5a55888d7f3d)
* Network ID = Global prefix and subnet combined

# Midterm Topics

NET-215 MidTerm Study Guide

Midterm is:

Network Protocols Overview
* Definition of a Network Protocol
* Definition of Protocol Suite
* Network Layer Models: Types and Benefits
* OSI Model: Order and basic purpose of the 7 layers
* Encapsulation: The role of “headers”

Ethernet and ARP
* Ethernet Frame Format
* MAC Address format and OUI
* Need for Layer2-Layer 3 Address Resolution
* Address Resolution Protocol - Order of Request
* ARP general message format
* ARP and Default Gateways
* ARP Bandwidth and Performance Issues
* ARP Caching
* Security concerns with MAC Spoofing
* Security concerns with ARP Spoofing
* General ARP Spoofing mitigation methods

Layer 3- Internet Protocol (IPv4)
* IP Important Functions
* IP Header Fields
* Time-to-Live
* Routing Principles
* Routing Tables
* Need for Routing Protocols
* Distance Vector vs. Link State Routing Protocols
* Interior Gateway vs. Exterior Gateway Routing Protocols

Layer 3 - NAT
* Purpose of NAT
* Functions of a NAT'ing Router
* IP Masquerading
* Port-Address-Translation (PAT)

Layer 3 - IPv6
* IPv6 address format (size, colon hex, zero compression, leading zeros)
* IPv6 Standard Subnetting (16-bit ID)
* IPv6 Header and differences with IPv4
* Creating an IPv6 address using SLAAC/EUI-64

Subnetting
* Following table will be provided- KNOW how to use it!
  - [NET215-VLSM-Tablefor Midterm.pdf](https://champlain.instructure.com/courses/2088096/files/280038721/download?wrap=1) 
* IP addresses for broadcast and network itself
* Useable host IP ranges per subnet
* CIDR and standard Subnet Mask notation