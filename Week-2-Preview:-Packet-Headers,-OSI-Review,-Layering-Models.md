Information on this page may be paraphrased or copied from Champlain College materials. Avoid coping as you may be committing plagiarism. This is for note-taking and academic purposes only.

*** 

## Important Notes from David Ginter (Copied from Canvas)

All of the specifications needed to connect network nodes and communicate between them.

Every layer of the OSI would have specifications written for it. 

The lower layers specify how the bits are physically transmitted from one location to another, typically over electrical cables, fiber optic cables, or radio waves.  There is the hardware on the network devices which translates the signaling on the physical media and converts it to bits. The bits are transferred to the next layers implemented in software on the nodes

The two layers that implement routing and messaging (network and transport layers in OSI) are what are most commonly thought of when referring to network protocols. This software needs to be installed into the kernel of the OS of the nodes. TCP/IP has consistently dominated these layers starting in 1995. IP implements addressing protocol and routing procedures. TCP implements end-to-end, connection-oriented, reliable connections. 

The top layers implement the services and service requests for the high-layer protocols. These services include web access, file transfer, messaging protocols, file transfers, and all of the other services that make the network useful

***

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

* RIP should be RIPv2
* The session layer in TCP/IP gets split between the application and transport because of the 3-way handshake. 

***

## Packet Headers Video: 

* Protocol implementations follow the layering model to pass the output from a protocol in one layer to the input protocol in the next. 

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/7f541ab3-5f0a-43fe-b133-a130ae0ba058)

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/21dd19a6-8393-489f-be48-9fb71dc24ebe)

Headers and Layers: 
* Each layer of protocol software ensures that the message arrives as expected, meaning the software on the two machines must exchange information. Additional information added by a protocol is known as a `header`, which is added by the sending layer.  

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/e997b68d-2779-44e0-9eac-b06286a8f0b7)

* When data gets passed down through the different layers, it gets `encapsulated`(wrapped) with headers that contain the metadata needed for the layer. 
* The process of prepending and appending bits to the data is known as `encapsulation`. 
* `As the packet moves closer to the physical layer, it adds a header layer. Once it's on the receiving computer, the header is removed as it climbs back up the OSI model.`

***

## OSI Model Review Video: 

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/eb225983-de7a-4d3c-85be-a6656b5b92eb) vs. ![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/64e60e01-b6d1-4668-83d4-c7a3fee14c0b)

Layer 7 Application: 
* Closet to the end user, the protocols used by the applications that users interact with directly. Ex. Email, web browsing, telephones. 
* High level protocols like HTTP

Layer 6 Presentation: 
* Presents data for the application or network. Ex. encryption and decryption of data

Layer 5 Session:
* Functions involving setup, coordination, and termination between applications at the end of the session. 
* Manages continuous exchange

Layer 4 Trasport: 
*  Communication from an application on one computer to an application on another computer. This includes setting specifications for the maximum rate a receiver can accept data, mechanisms to avoid network congestion, and data arriving in the correct order. 
   - Data reliability

Layer 3 Network: 
* Specifying communications across the internet. This includes logical addressing (IPs), packet forwarding, and packet routing. 

Layer 2 Data Link: 
*  Node-to-node data transfer. Network Adapters (NICs) use MAC Addresses to send packets to the next NIC. 
   - Sending raw bits (1s and 0s) 

Layer 1 Physical: 
* How the data is actually physically sent between the nodes. 