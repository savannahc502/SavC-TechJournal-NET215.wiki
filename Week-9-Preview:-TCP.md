Information on this page may be paraphrased or copied from Champlain College materials. Avoid coping as you may be committing plagiarism. This is for note-taking and academic purposes only.

*** 

## TCP Intro Video
TCP: Transport Control Protocol that occurs at OSI Transport Layer 4 

### IP vs. TCP 
* Uses the "best effort" delivery method -- gets the data to a primary destination and that's it. 
* TCP is a Layer 4 Protocol that improves upon the "best effort" when needed! It provides reliable transport service. 
  - Guarantees prompt and reliable communication
  - Data is delivered in exactly the same order it was sent
  - No loss or duplication

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/c2aebda0-d93c-4cc0-ba37-97e29b42c183)
* This is how TCP views the underlying Internet -- everything below it is "just the network" 
  - TCP uses IP to carry messages
  - IP treats TCP messages as data to be transferred by examining the header

### The Service TCP Provides to Applications
* Connection Orientation
  - An application must first request a connection to a destination
* Point-to-Point Communication
  - Each TCP connection has exactly two endpoints
* Complete Reliability
  - TCP guarantees that the data sent across a connection will be delivered completely and in order
* Full Duplex Communication
  - Allows data to flow in either direction at the same time

### TCP Header

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/37cd7eae-e256-4b5e-bb5b-f4c482605c31)

Source and Destination Port
* A TCP header first contains the Source and Destination Port
* 16-bit numbers (0-65,535)
* Source POrt helps identify the "application" sending the packet
* Destination Port helps identify the "application" to receive the packet
  - This can be seen in a Wireshark capture

Sequence and Acknowledgement
* 32-bit numbers to keep track of communication
* Sequence is tracking what is being sent in that direction
* Acknowledgement is tracking what has been received in that direction 

TCP Flags: 
* TCP Flags are found in specific locations in the TCP header
* A "1" indicates that the flag is set
* A "0" indicates that the flag is not set. 
* Examples of flags: 
  - URG: 106
  - ACK: 107
  - PSH: 108
  - RST: 109
  - SYN: 110
  - FIN: 111

### TCP Features to Focus on in NET-215:
* Connection-Orientation: Establishing connections with the **3-way handshake** and session teardown
* Sequencing: Keeping track of data in **both directions** of the TCP communication 
* Reliability: **Acknowledging** the receipt of packets so that missing ones are detected and re-sent


## TCP 3-Way Handshake Video

## TCP Sequence Numbers Video

## TCP Sliding Windows Video

## TCP Window Scale Factor Video

## TCP Adaptive Retransmission Video