Information on this page may be paraphrased or copied from Champlain College materials. Avoid coping as you may be committing plagiarism. This is for note-taking and academic purposes only.

*** 

## Subnet Masks Video

* IP address have both the Network ID and the Host ID, with the Network ID at the beginning of the address
  - IP addresses are always 32 bits long
  - Net IDs can be 9-32 bits, and the Host ID is the leftover bits
  - Subnet Masks define how many bits are in the Net ID

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/20b7850a-2e1a-4be0-8e8a-c0584c687eba)

* Subnet Masks use 1s and 0s to indicate the corresponding bit of the IP address
  - The network ID is set to 1, and the host ID is set to 0 
  - Subnets can be displayed as Dotted Decimal Notation (255.255.192.0) or as CIDR Notation (/18)
    - These are both ways to represent 1111111 1111111 11000000 00000000

* Memorizing the first 8 places in binary can help
  - The highest value in an octet is 255 (11111111)
    - 128+64+32+16+8+4+2+1 = 255

Examples of CIDR Conversion from Video: 

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/b52e0c75-872b-4058-9344-5d931d5d18af)

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/e76f6b68-14a7-46b2-abf4-4fd7c7b11241)

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/01b2713f-b8a7-4250-bbed-db8e9c280c01)

## IP Address Intro Video

MAC Addresses Vs. IP Addresses
* MAC Addresses: 
  - Burned into the NIC
  - Layer 2
  - Used by NIC to receive packets
* IP Addresses: 
  - Assigned by Net Admin (Static or Dynamic)
  - Layer 3
  - Uniquely identifies a host on the network 

IP Addresses: 
* 32-bit number (string of 0s and 1s)
* Displayed as four 8-bit numbers with dots in between 
* Converted to dotted decimal notation for us to read easier


## BitWise Math for Subnetting

[More Notes on Classic Subnetting](https://github.com/savannahc502/SavC-TechJournal-FirstYear/wiki/NET-150_SP23#week-6-ip-addressing )

Let's take the IP address 129.170.56.45/24
- /24 is the number of 1s out of 32 (4 Octets), when converted to binary, that are designated to the Net ID. So, /24 CIDR in binary is 11111111 11111111 11111111 00000000. 
  - Convert 11111111 11111111 11111111 00000000 to dotted decimal > 255.255.255.0
  - So, /24 CIDR is the 255.255.255.0 subnet mask. 
- **The CIDR shows the subnet mask with an IP address as shorthand, which is why we started with 129.170.56.45/24** 

IP Addresses have two parts: 
1. The Network ID 
1. The Host ID
   - The subnet mask determines the split between the two

To determine usable hosts of a network using the subnet mask, take 2 to the power of the number of host bits (the 0s) when the subnet mask is converted to binary. So, for /24 aka 255.255.255.0, the last 8 bits are the host bits. 
- So, 2^8 is 256. 
- The first and last IP address in a subnet net will be the network address id and the broadcast address, respectively. 
  - This means that the /24 CIDR notation indicates 254 usable hosts. 

**Bitwise AND Operations**

Information: 
* /24 CIDR: 255.255.255.0
* /24 Binary: 1111111 1111111 1111111 0000000
* IP Address: 129.170.56.45
* IP in Binary: 10000001 10101010 00111000 00101101


Bitwise AND Operations:
* 0 and 0 = 0 
* 0 and 1 = 0
* 1 and 0 = 0 
* 1 and 1 = 1

Bit AND Math: 

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/cb54754e-d8a9-4920-8bb9-d2c99609782d)
* This result is the SUBNET ID aka NETWORK ID
* 10000001 10101010 00111000 00000000 to dotted decimal = 129.170.56.0

So, 129.170.56.45/24 has a Network ID of 129.170.56.0 and a Host ID of 0.0.0.45. 


### Helpful Websites: 
* Spreadsheet with Auto Conversion: https://docs.google.com/spreadsheets/d/1xds_hJPDDlFM9qNI43pHYjBQlq55hr4hATYmNKOjU1Y/edit#gid=0
* https://techlibrary.hpe.com/docs/otlink-wo/CIDR-Conversion-Table.html
* https://www.baeldung.com/cs/subnet-and-host-from-ip
* https://flylib.com/books/en/2.56.1.54/1/
