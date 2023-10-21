Information on this page may be paraphrased or copied from Champlain College materials. Avoid coping as you may be committing plagiarism. This is for note-taking and academic purposes only.

***

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/6a52c6b3-d513-45e8-9b6a-9a42a2885e2c)
* We were given this packet tracer file and had to follow along with the two following YouTube videos. This is the first time I am configuring IPv6 in packet Tracer. 
  - https://www.youtube.com/watch?v=FVf-GvUVm5U
  - https://www.youtube.com/watch?v=Y3z-eK1jczc

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/d9ba7d1a-204d-44a7-92b9-1aa12a132bbf)
* PC1 > Desktop > IP Configuration 
* Notice how the Link-Local Address is already established -- if you ping this from PC2 it should work. 

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/a7d3e53d-3bc7-421b-9b0c-4131a45bf5fc)
* Next is to configure the router to handle IPv^6. 
* `enable` > `conf t` > `ipv6 unicast-routing`

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/9d7e7808-aeee-4da1-8e01-d66a3ae03525)
* We are now going to create a link-local IPv6 address on the router g0/0 interface
  - The address can be unique and short/easier to remember when manually done since it's significant locally. 
* `enable` > `conf t`
* `int g0/0` > `ipv6 address FE80::1 link-local` > `no shut`

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/c8051f60-682b-41be-b4a3-fff91c4520bd)
* Do the same for the g0/1 interface
* Since link-local addresses are only locally significant, they don't need to identify one network from another

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/5b65055d-b936-459b-913a-a58d48ee2881)
* You should be able to ping the router interface via the link-local address of FE80::1 from PC1
* Link-local addresses are not routable, so PC0 cannot communicate with PC1 or PC2 even though it can communicate with the gateway. 
* Note to self: Review Han's Notes on Unicasting https://github.com/Hsanokklis/2023-2024-Tech-journal/wiki/Assignment-4-1%3A-Interior-Routing-Protocol-Assignment#ripv2-and-ospf-research


## Unicast Configurations 
All of the PCs and the router interfaces have local-link addresses, but IPv6 unicast addresses have to be assigned so cross-network communication can occur. 
* To do this, we will need two subnets
* In Cisco Academy, the Global Unicast address is used for academic purposes is 2001:DB8 (this is the internet registry prefix) -- ISP would give the next part, in the academy it's often ACAD
  - For this practice, we will use AAAA for "our company". 
* So far we have 2001:DB8:AAAA -- Now we need the subnet of 000A, or A
  - The Network Prefix is thus 2001:DB8:AAAA:000A
    - Registry Prefix: 2001:DB8
    - ISP Assigned Site Prefix: AAAA
    - Subnet: 000A
* `2001:DB8:AAAA:A::1` will be the shorthand address of the first host (router interface) on Subnet A
  - The one is to signify the first host of the subnet, :: to signify padding zeros 
    - Host ID/Interface ID: 0000:0000:0000:0001

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/5ccc9576-d6fc-49a4-a654-ccd3236b3b84)
* Assigned the Router's g0/0 interface 2001:DB8:AAAA:A::1/64, and g0/1 interface 2001:DB8:AAAA:B:1/64 Unicast Addresses

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/6b4209ac-8a56-4d2e-b894-23aed6162477)
* Now that the Router Interface has Unicast, the IPv6 addresses of the PCs can be automatically assigned. This is PC1. 


![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/a9096927-ddd2-4f96-a22f-51b49f06dc70)
* This is PC2


![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/f4c6653a-4707-4d56-805a-eb785070edbf)
* This is PC0


![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/d94ad90e-e002-468b-bf68-224bfb1e3556)
* PC1 can now ping PC0 via IPv6 addresses
