_**The TCP/IP Guide by Charles M. Kozierok, Chapter 5: General OSI Reference Model Issues and Concepts**_

Notes on The Reading: 
***

_**History of the OSI Reference Model:**_
* `OSI (Open Systems Interconnection) reference model` provides a framework for designing networks and explaining how they work (universal language) that is widely accepted. 
* Created in 1980's by the merging of two reference models created by ISO and CCITT
* O.G. purpose was not for education, but to create a widely adopted suite of protocols called the _OSI Protocol Suite_. However, TCP/IP became the standard. 
* Still very useful for education and development since it defines layers and concepts that make networks easier to understand and discuss. 

**_The Benefits of Networking Models_**
* `Training and Documentation`: Easier to explain in chunks
* `Specialization`: Different layers provide time for specialization 
* `Easier Design Modification and Enhancement`: Easier to make changes 
* `Modularity`: Easier to interchange parts and procedures 

_**Why Understanding the OSI Reference Model Is Important to You**_
* `Theoretical`, but helpful in understanding networking protocols and technologies. 

_**How to Use the OSI Reference Model**_
* Use it but don't overuse it -- it's okay and normal if everything does not fit perfectly into the model. 
* Use it if it helps, don't use it if it makes things more complicated > it's a _tool_
* The upper layer boundaries (session, presentation, application) get fuzzy with overlap. 
* OSI model best fits a LAN network, as there is a lot of overlap in a WAN
* Think about the highest layer a device functions at. 

_**OSI Reference Model Networking Layers, Sublayers, and Layer Groupings**_
* Lower Layers (1-4): Physical, Data Link, Network, Transport. Deals with formatting, encoding, and transmitting data > moving it around. 
* Upper Layers (5-7): Session, Presentation, and Application. Deals with user interaction and implementing applications. The boundaries between these layers are less clear. 
* "As you go up the layer stack, you move away from concrete, hardware-specific functions to ones that are increasingly abstract, until you reach the realm of user applications at layer 7."

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/6c3a816b-7d0d-4573-b33f-981783f9ab0b)

**_"N" Notation and Other OSI Model Layer Terminology_**
* Layer Names and Numbers
* `N Notation`: "generically refers to a number within the computer world." 
* `Protocols and Interfaces`: Protocols are communications between logical or physical devices at the same layer of the model. Interfaces represent information moving between adjacent layers. 
* Network Stacks: an entire set of layers
* Entities, Functions, Facilities, and Services 

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/3e14c8dc-4355-4662-ac96-9114bcdc368a)

_**Interfaces: Vertical (Adjacent Layer) Communication**_
* Interfaces deal with transmitting data between layer N and Layer N+1 or N-1. 
* `Vertical Communication`

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/42b3108b-15eb-402b-b216-d3512617e1bb)
* This concept isn't always perfect, as some real-world implementations may cause, for example, a device in layer 7 to communicate with a layer 5 device. 

_**Protocols: Horizontal (Corresponding Layer) Communication**_
* "Each layer in the OSI Reference Model has a particular role (or roles)—a set of general tasks for which it is responsible." 
* `Horizontal communication` and `logical communication`
* Protocol in the OSI Model "refers specifically to a set of communication rules, instructions, and procedures that describe communication between specific software or hardware elements running at the same layer on different machines within a network."

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/6cec469b-70b5-40d8-a9aa-78063219ed62)

_**Data Encapsulation, Protocol Data Units (PDUs), and Service Data Units (SDUs)**_
* Messages sent between protocols are called `protocol data units (PDUs)`.
* Communications are logical, except for layer 1 which is hardware. 
* "The message used to communicate information for a particular protocol is called its `protocol data unit (PDU)` in OSI model terminology. That PDU is passed down to the next lower layer for transmission; since that layer is providing the service of handling that PDU, it is called the lower layer's `service data unit (SDU)`. The SDU is encapsulated into that layer's own PDU and, in turn, sent to the next lower layer in the stack, proceeding until the physical layer is reached. The process is reversed on the recipient device. In summary, a layer N PDU is a layer N-1 SDU, which is encapsulated into a layer N-1 PDU."

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/1e5fad9d-ffd0-48ae-b43f-e9dc76af62da)

**_Indirect Device Connection and Message Routing_**

"In the OSI model, the process of routing occurs when data is sent not directly from transmitter to ultimate recipient, but indirectly through the use of an intermediate system. That device, normally called a router, connects to two or more physical networks, and thus has multiple interfaces to layer 2. When it receives data, the data passes up only to the network layer, where it is repackaged and then sent on the next leg of its journey over the appropriate layer 2 interface."

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/48d5b253-a2c8-4ce1-90d7-dfc425b86710)
