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
* Reliable Connection Startup
  - TCP allows two applications to reliably start communication using the 3-way handshake
* During the 3-way handshake to start a connection...
  - ... each side sends a control message that specifies an initial buffer size (for flow control) and a sequence number
* TCP's 3-way exchange is necessary and sufficient to ensure unambiguous agreement
  - despite packet loss, duplication, delay, and replay events
  - The handshake ensures that TCP will not open or close a connection until both ends have agreed. 

### The TCP 3-way SYN/ACK Packets
* The first packet in the handshake is a synchronization segment (SYN flag set in the TCP header) from client to server
* The second packet in the handshake is a SYN/ACK
  - It acknowledges (ACK Flag) the SYN and session started from the client to the server
  - It sends its own SYN to start the session from server to client (bi-directional communication)
    - Does both in same, which is why it's both SYN and ACK Flagged
* The third packet in the handshake is the ACK (acknowledgment) from the Client back to the Server that the Server-to-Client session is up. 

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/30176325-5310-4949-86ce-a9e6d8a75ed5)
* This is the visualization of the connection establishment that the TCP 3-way handshake completes

### TCP Connection Termination
TCP also has a session termination process
* Graceful Connection Shutdown
  - TCP ensures that both sides have agreed to shut down the connection
  - A connection that is left open can be a security risk
* TCP FIN segments to close
  - FIN flag is used to close the connection
  - a FIN and ACK are sent in each direction to guarantee that all data has arrived before the connection is terminated 

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/92099466-6945-4fd7-a27b-8b5b502b9d87)
* This is the visualization of the connection termination that the TCP 3-way handshake completes
  - Sometimes this may be a four-way if the delivery is not complete

## TCP Sequence Numbers Video
TCP requires each end of a connection to generate a `random 32-bit sequence number` that becomes the initial sequence _**in that direction**_. 
* Why random sequence numbers? (SEQ #'s)
  - Random SEQ's are used to prevent people guessing the sequence number and stealing someone's session (the probability of selecting a random value that matches the sequence used on a previous connection is low). 
  - If an application attempts to establish a new TCP connection after a computer reboots: 
    - TCP chooses a new random number so TCP avoids replay problems -- sequence numbers on the new connection will differ from sequence numbers used on the old connection. 

## TCP Sliding Windows Video

## TCP Window Scale Factor Video

## TCP Adaptive Retransmission Video