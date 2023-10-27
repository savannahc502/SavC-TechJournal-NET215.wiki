# Lab 9-1: TCP Handshake and Connection Termination

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/4f4b9a25-d77d-474e-80e5-cd2f47407430)
* The red box encloses the three packets for a TCP handshake.

TCP Ports:
* Client/Browser TCP Port: 57387
* Server TCP Port: 80

SEQ/ACK Numbers:
* What is the initial Sequence # for communication from the Browser to the Server?: 1984097314
* What is the initial Sequence # for communication from the Server to the Browser?: 4143825931
* What is the Ack# indicating that the packet from Browser to Server was received? 1984097315
* What is the Ack# indicating that the packet from Server to Browser was received?: 4143825932

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/4c4e8f8c-63b5-4d95-a99a-5125b73e9082)
* The red box encloses the three packets for a graceful TCP termination.

Based on the Sequence and Ack #'s found in the FIN/ACK packets you included in your screenshot:
* How many bytes were sent from browser to server? Server to browser?
  - Both increase by 1 Byte when you do the typical calculations – however, this is a “phantom byte.” Acknowledge packets increase the sequence number by one even when data is not sent.
  - (4085806590 - 4085806591) = 1
  - (1104802490 - 1104802491) = 1

CORRECTION:

Based on the Sequence and Ack #'s found in the FIN/ACK packets you included in your screenshot:
How many bytes were sent from browser to server?  Server to browser?
* Browser to Server: 4085806590
* Server to Browser: 4085806591


# Lab 9-2: TCP Sequence Numbers Table

| --- | SRC IP | DST IP | SRC Port | DST Port | SEQ # | ACK # | Data Length | 
| --- | ------ | ------ | -------- | -------- | ----- | ----- | ----------- | 
| SYN | 216.93.147.23 | 66.211.183.135 | 4181 | 80 | 330 | - | 0 | 
| SYN/ACK | 66.211.183.135 | 216.93.147.23 | 80 | 4181 | 1200 | 331 | 0 | 
| ACK | 216.93.147.23 | 66.211.183.135 | 4181 | 80 | 331 | `1201` | 0 | 
| Browser GET | 216.93.147.23 | 66.211.183.135 | `4181` | `80` | 331 | 1201 | 428 | 
| Web Server ACK | 66.211.183.135 | 216.93.147.23 | 80 | 4181 | 1201 | `759` | 0 | 
| Web Response 1 | 66.211.183.135 | 216.93.147.23 | 80 | 4181 | 1201 | `759` | 1460 | 
| Browser ACK | 216.93.147.23 | 66.211.183.135 | 4181 | 80 | 759 | 2661 | 0 | 
| Web Response 2 | 66.211.183.135 | 216.93.147.23 | `80` | `4181` | `2661` | `759` | 1460 | 
| Browser ACK | 216.93.147.23 | 66.211.183.135 | 4181 | 80 | `759` | `4121` | 0 | 
> BE CAREFUL! Notice the patterns, see which sequence we are in dependent on which data load is being discussed and acknowledged. The first attempt I wrote 760 instead of 759 for the third and second to last boxes. 


# Lab 9-3 TCP Window Size and Retransmission 

**_Capture 1:_**

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/589a8015-8b8d-4e3d-bc33-6e6294f14d96)
* Initial Window Size Set by Client: 65535 bytes
* Window Scale Set by Client: Multiply by 32 bytes

*** 

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/652e10b4-8049-4ca9-921c-038130a93dec)
* Window Size Value: 4122
  - This is the actual value set in the 16-bit "Window" field in the packet
* Calculated Window Size: 131904
  - This is the actual # of bytes that the Client can receive (Scale Bytes x's Window)

*** 

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/7dd7a052-1685-4c83-8e8b-a14291d5598e)
* Window Size Value: 4079
* Window Size Calculated: 130528
  - Notice that there is some "adaptation" or "variance" as the session develops

*** 

**_Capture 2:_**

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/b7102c43-cbd5-43aa-961b-a5439eeb94d4)
* Packet 1 was received by 10.3.71.7 but the client's window was full (maybe wrong answer?)

***

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/4dea071d-f37d-4965-b5e5-2e087f8b0e00)
* The TCP/IP RTO was 1 second in packet 3
  - This value keeps increasing by a few seconds in each packet
  - `RTO: Retransmission TimeOut`

*** 

**_Capture 3:_**

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/4a82554c-310f-436a-b7fa-967fdde2809a)
* Packet 1 was received by 172.31.136.85 but the client's Window was full

***

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/677e0a3c-5a69-4e3d-878f-699a92a0ffb3)
* Packet 4 is sending the server that its window size is 0 
* Packet 5 is the server repeating the last ACK to see if the client's window size has changed 

***

_**Capture 4:**_

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/245e8de0-c38e-403b-ac6f-d350a0ecf2f2)
* Packet 4 has a window size of 0
* However, packet 5 has a window size of 64240
* Therefore, in Packet 6 192.168.0.30 resumes sending data to client following pause for zero-window on client