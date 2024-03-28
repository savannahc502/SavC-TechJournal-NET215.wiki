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