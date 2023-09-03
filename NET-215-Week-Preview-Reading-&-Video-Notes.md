# Week 2 Preview: Packet Headers, OSI Review, Layering Models 

## Layering Models Video: 

* A `Network Protocol` defines rules and conventions for communications between network devices. 
* A `Protocol Suite` is a set of protocols designed to work together (most notably TCP/IP). 
* A `Layering Model` is an **_abstraction_** that separates protocols based on function rather than implementation. 

Two Types of Networking Models: 
* `Protocol Model`: Matches the structure of a particular protocol suite. TCP/IP is a protocol model because it describes the specific functions that occur at each layer of protocols within the TCP/IP suite. 
* `Reference Model`: A type of layering model, which provides consistency by describing what has to be done at each layer but not how it should be done (aka it doesn't define implementation). The most common example is the `OSI Model`.

Benefits of a Layering Model: 
* Assists in protocol design because it defines what has to occur at each layer/step
* Fosters competition/collaboration
* Prevents new technologies from interfering with technologies of different layers
* Provides a common language to networking professionals

OSI and TCP/IP Models: 

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/9e54f3df-1c16-4db3-a500-43c9245c13d5)

***
## Pakcet Headers Video: 

***

## OSI Model Review Video: 

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/eb225983-de7a-4d3c-85be-a6656b5b92eb) vs. ![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/64e60e01-b6d1-4668-83d4-c7a3fee14c0b)

Layer 7 Application: 
* Closet to the end user, the protocols used by the applications that users interact with directly. Ex. Email, web browsing, telephones. 

Layer 6 Presentation: 
* Presents data for the application or network. Ex. encryption and decryption of data

Layer 5 Session:
* Functions involving setup, coordination, and termination between applications at the end of the session. 

Layer 4 Trasport: 
*  Communication from an application on one computer to an application on another computer. This includes setting specifications for the maximum rate a receiver can accept data, mechanisms to avoid network congestion, and data arriving in the correct order. 

Layer 3 Network: 
* Specifying communications across the internet. This includes logical addressing (IPs), packet forwarding, and packet routing. 

Layer 2 Data Link: 
*  Node-to-node data transfer. Network Adapters (NICs) use MAC Addresses to send packets to the next NIC. 

Layer 1 Physical: 
* How the data is actually physically sent between the nodes. 