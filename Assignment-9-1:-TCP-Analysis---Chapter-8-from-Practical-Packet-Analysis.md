TCP Analysis - Chapter 8 from Practical Packet Analysis, 3rd Edition, Chris Sanders and Assignment Questions Notes
***

# TCP Packet Structure

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/3241e3d6-9284-4000-9a48-179d1bc7765e)
* `Source Port:` The port used to transmit the packet.
* `Destination Port`: The port to which the packet will be transmitted.
* `Sequence Number`: The number used to identify a TCP segment. This field is used to ensure that parts of a data stream are not missing.
* `Acknowledgment Number`: The sequence number that is to be expected in the next packet from the other device taking part in the communication.
* `Flags`: The URG, ACK, PSH, RST, SYN, and FIN flags for identifying the type of TCP packet being transmitted.
* `Window Size`: The size of the TCP receiver buffer in bytes.
* `Checksum`: Used to ensure the contents of the TCP header and data are intact upon arrival.
* `Urgent Pointe`r: If the URG flag is set, this field is examined for additional instructions for where the CPU should begin reading the data within the packet.
* `Options`: Various optional fields that can be specified in a TCP packet.

# TCP Ports 
`TCP communication occurs over source and destination ports`. 
* `System Port Group`: Ports 1-1023 (0 is reserved). "Well-known, established services generally use ports that lie within the system port grouping." > the Destination/Server Port
* `Ephemeral Port Group`: Ports 1024-65535, typically. "Only one service can communicate on a port at any given time, so modern operating systems select source ports randomly in an effort to make communications unique." > Source Ports

## View a TCP Conversation in Wireshark
* In Wireshark - go to Statistics - Conversations - and click the TCP tab
* "Wireshark maintains a list of ports and their most common uses... the labeling of these ports can be confusing, so it’s typically best to disable it by turning off transport name resolution. To do this, go to Edit ▶ Preferences ▶ Name Resolution and uncheck Enable Transport Name Resolution."

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/d874e734-3a1e-4d84-8562-df16f3f20b11)
* What is the IP address of the client/browser?: 172.16.16.128
* What is the IP address of the first web server it communicates with?: 212.58.226.142
* What is the IP address of the second web server?: 67.228.110.120
* What is the ephemeral port used in the conversation/session with the first web server?: 2826
* What is the ephemeral port used in the last conversation with the second web server?: 2827
* What is the system/service port used in the conversation?: 80

# TCP Three-Way Handshake

# TCP Teardown

# TCP Resets