Information on this page may be paraphrased or copied from Champlain College materials. Avoid coping as you may be committing plagiarism. This is for note-taking and academic purposes only.

*** 

# **Lab 2-1: Intro to Wireshark**

Instructions: "Wireshark is a valuable tool in networking and security. The packet capture for this lab is in Google Drive. The purpose of this activity is to refresh and augment your existing Wireshark knowledge and skill as well as initiate reasoning associated with TCP/IP communications. You will analyze the network traffic from a simple web page transfer.  While answering the questions, try to think about the concepts involved rather than just getting a number to fill in."

Notes: 

* Very similar to a lab in SEC-250. The GitHub entry for this lab can be found here: https://github.com/savannahc502/SavC-Champlain-Tech-Journal/wiki/SEC-250_SP23#week-10-firewalls-intrusion-detectionprotection-systems

* The value in the length column is called the `Frame`. "The frame is the packet encapsulated in a layer 2 protocol, in this case Ethernet.  The Packet starts at the IP header and includes the TCP Header and the packet data."

* You can filter conversations in WireShark to observe particular traffic and conversations. For example, take these lab instructions: 
> "There are actually 2 web (HTTP)  conversations in this stream.  We want to concentrate on the first one. In the top frame of the Wireshark window, right-click on the first packet. Choose the option for Conversation filter (TCP).  This limits the packets displayed to the primary TCP conversation (the second conversation is an ad pop-up). Notice that the filter field in Wireshark now indicates traffic between these two endpoints." 

* "The maximum packet size for Ethernet is 1500 bytes. Note that all TCP traffic has associated acknowledgment (ACK) packets that have no data, just the TCP and IP headers.  Thus their packet length is 40 and total frame (Ethernet) size of 54." 

***