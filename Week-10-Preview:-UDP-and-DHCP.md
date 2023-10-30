Information on this page may be paraphrased or copied from Champlain College materials. Avoid coping as you may be committing plagiarism. This is for note-taking and academic purposes only.

*** 

## Intro to UDP Video 

Two Possible Transport Layer Protocols: 
* [Transmission Control Protocol (TCP)](https://github.com/savannahc502/SavC-TechJournal-NET215/wiki/Week-9-Preview%3A-TCP)
  - Provides ports for transport layer addressing 
  - Guaranteers data will arrive completely and in order
  - Flow control handling using [sliding windows](https://github.com/savannahc502/SavC-TechJournal-NET215/wiki/Week-9-Preview%3A-TCP#tcp-sliding-windows-video)
* **User Datagram Protocol**
  - Provides ports for transport layer addressing _only_
    - While TCP/IP and UDP are not the only layer four addressing protocol suites, they're the only widely implemented ones. 


### UDP Header

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/5498e306-0eb4-4b93-bac0-05391a0604ca)
- Checksum optional, data is encapsulated 
- [TCP Header Comparison Diagram](https://github.com/savannahc502/SavC-TechJournal-NET215/wiki/Week-9-Preview%3A-TCP#tcp-header)

### The Viability of UDP 

UDP is designed to be simple and fast: 
* While TCP is more reliable, that reliability requires more overhead/complexity = more time!
* UDP does not establish connections, you can lose data and transmissions are unreliable 
  - Therefore, `UDP is only utilized if reliability isn't the priority`. 

When to Use UDP: 
* Performance is more important than completeness
  - Example: streaming does not require no disruptions and retransmissions are not needed
* The exchanges are short
* The application (layer seven) deals with reliability elsewhere
* The connection does not require the acknowledgment of flow control functionality 
  - Conversely, TCP would be used when reliability and flow control are necessary to functionality, the the transference of files. 

## Ports Video
* TCP and UDP use the concepts of `ports` and `sockets` for virtual software addressing 
  * Ports and sockets enable many applications to function simultaneously on a singular IP device 

### Multiplexing/Demultiplexing

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/a8f612d7-8b51-4a5e-b077-17b2b4a6cc47)
* Sent data is multiplexed for transmission using the same IP and physical connection
* Received data is de-multiplexed and passed to the appropriate application

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/1022eb15-80af-4bec-8561-04525543e5e3)
* Source and Destinations port numbers are included in the TCP and UDP headers
  - 16-bit field allows for 65,535 possible ports
* Each port within an IP device identifies a particular software process
  - Therefore, de-multiplexing occurs with port numbers

### Port Number Assignments
IANA manages port-number assignments to ensure universal compatibility. The numbers are divided into three ranges: 
* Well-known port numbers for common applications: 0-1023
* Registered port numbers for other applications: 1024-49151
* Private/Dynamic Port numbers used without IANA registration: 49152-65535
  - System admins could configure and change port numbers easily if they wanted to 
* [Ephemeral vs. System Ports](https://github.com/savannahc502/SavC-TechJournal-NET215/wiki/Assignment-9-1%3A-TCP-Analysis---Chapter-8-from-Practical-Packet-Analysis#tcp-ports)

Ports and the Client-Server Model
* Clients initiate communication using TCP and UDP
  - Clients need to know the port number of the server process
* Servers must port numbers known by their clients
  - Well-known and registered port numbers must identify server processes
* Therefore, Clients send requests using the known server port number as the destination port number 
  - Ex. requesting the web server of the machine with port 80

Client ([Ephemeral](https://github.com/savannahc502/SavC-TechJournal-NET215/wiki/Assignment-9-1%3A-TCP-Analysis---Chapter-8-from-Practical-Packet-Analysis#tcp-ports)) Ports
* As Servers reponsd to clients, the clients do not need a known port and can pick a random `ephemeral` port to include as the source port on the request


### Sockets
`Socket`: The overall identifier of a TCP/IP application process on a device is the _combination_ of its _IP Address_ and _port number_
* `Notation: <IP Address>:<Port Number>` 
  * Website running on 41.199.222.3, the socket would be: 41.199.222.3:80

`Socket Pair`: Each _connection_ is uniquely identified using the combination of the client socket and the server socket. 
* For example, the server destination is 41.199.22.3:80 and the client source is 177.41.72.6:3022

## DORA Details Video
Previous Notes: 
* [SYS 255 Class Notes on DHCP](https://github.com/savannahc502/SavC-TechJournal-SYS255/wiki/SYS-255-DHCP-Notes-9-19-23)
* [More SYS 255 DHCP Notes](https://github.com/savannahc502/SavC-TechJournal-SYS255/wiki/DHCP-Notes)

## DHCP Header Video

## DHCO Intro Video

