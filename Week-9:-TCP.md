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

# Lab 9-2: TCP Sequence Numbers Table

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/ac1a6475-9b0c-4e50-82e1-bc6c545310a8)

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