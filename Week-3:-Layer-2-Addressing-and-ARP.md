Information on this page may be paraphrased or copied from Champlain College materials. Avoid coping as you may be committing plagiarism. This is for note-taking and academic purposes only.

*** 

# **Lab 3-1: ARP Observation Lab**

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/13aba18b-3149-4a31-918b-91fd28510cce)
* Open the Kali Linux VM and type _ip route_

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/28b9995c-add0-4584-8e8b-f2e9c776d219)
* Run _sudo ip neigh flush all_ to clear the ARP history

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/f450855f-4899-447d-855f-c876ffb0a498)
* Use Wireshark to run a capture of a ping going to the instructor's workstation
* Packet 68 shows the ARP request for the 192.168.3.100 instructor's workstation from my 192.168.3.134. 
* Request Source MAC Address: 00:0c:29:aa:19:9e
* Request Destination MAC Address: ff:ff:ff:ff:ff:ff (general broadcast MAC) 
* Request Message: “Who has 192.168.3.100? Tell 192.168.3.134”

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/26541f4e-5e00-4f2a-80b3-f8c4d663a575)
* This is the reply back to the ARP request of the instructor's IP address. 
* Reply Source MAC Address: 48:21:0b:33:74:f7 (instructor’s workstation)
* Reply Destination MAC Address: 00:0c:29:aa:19:9e (my workstation)
* Reply Message: “192.168.3.100 is at 48:21:0b:33:74:f7”

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/5f28c27c-cc26-41be-ad37-651b62c725b6)
* Next I recorded Wireshark, after clearing ARP again, when I pinged the google 8.8.8.8
* Request Source MAC: 00:0c:29:aa:19:9e
* Request Destination MAC: ff:ff:ff:ff:ff:ff 
* Reply Source MAC: d0:81:c5:23:bd:80
* Reply Destination MAC:  00:0c:29:aa:19:9e
* ARP protocol only works with the LAN since it is communicating about data-link layer information, aka hardware information (the MAC is assigned by the hardware NIC). So, when a ping is sent outside of the LAN, the ARP protocol can only let us know the gateway’s MAC address in response since it is the closest to the edge of the LAN. 

# **Lab 3-2: MAC OUI and MAC Spoofing Lab**

**_Objective_**: "Understand the Organization Unit Identifier in a MAC address and observe the potential of MAC address spoofing"

_**Goals**_: "Identify and decode the MAC address OUI. Use a MAC changing tool to spoof a MAC address"

"_**The OUI:**_
* The first 24 bits of a MAC address for a network-connected device, which indicate the specific vendor for that device.
* The IEEE assigns OUIs to vendors
* OUI Lookup Site: https://www.wireshark.org/tools/oui-lookup.html 
* Remember: second 24 bits of MAC is the unique serial assigned to the device by the manufacturer"

_**Procedure**_: 

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/75ec98f4-46e4-4883-a61e-f095606800a1)
* Use _ip route_ to find the default gateway (192.168.3.250)

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/af563798-57b4-46ed-bc99-7f3f30150b39)
* Do a Wireshark capture while pinging the default gateway. The goal is to find the default gateway's MAC address (d0:81:c5:23:bd:80)

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/0921e235-f1b2-4490-90ef-6ceeccb03af4)
* Using the Wireshark OUI lookup (https://www.wireshark.org/tools/oui-lookup.html), type in the defualt gateway's MAC address to get the OUI number and vendor info --> D0:81:C5 Juniper Networks

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/bf53d295-b34a-4e5e-8b23-bdb031fa0d74)
* MAC addresses are assigned on NIC hardware. However, VMs and some USB reliant NICs have to use software in order to assign a MAC. Thus, the MAC address can be changed. 
* You can spoof MAC addresses on the kali linux vm 
* Above picture shows the `macchanger` command that allows MACs to be changed, with the `--help` command to show all options. 


![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/aca53a03-bd08-4576-b992-2c7b0b7b64ec)
* Type `macchanger -s eth0` to see the current MAC and permanent MAC. 

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/0791bd9a-3f0e-4a5c-9192-a8a6087b9040)
* Find an OUI you want to use to spoof the MAC -- I chose the Atari 00:00:36. The lab asked us to use the serial de:fa:ce
* Use the commad `sudo macchanger -m xx:xx:xx:de:fa:ce eth0`, where xx:xx:xx is the spoofed OUI.

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/687008f5-eed2-4179-885a-5841adc309d2)
* Here you can see the spoofed MAC address. 