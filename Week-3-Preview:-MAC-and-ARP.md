## ARP Intro Video

**Layer 2 (Data Link) Addresses**
* MAC (Media Access Control) Addresses, assigned by the NIC
* Local transmissions between hardware devices that are able to communicate directly

**Layer 3 (Network) Addresses** 
* Allows for indirectly connected devices to communicate (on different networks), like IP addresses. 

**Need for Address Resolution**
* When a request is sent using IP, it sends one hop at a time between one `physical network` to the next.
* Each hop, a transmission occurs at the physical and data link layers using MAC addresses. 
* This keeps happening until the request reaches the router nearest the destination and uses the MAC address.

**Address Resolution**
* `Address Resolution`: Translating an IP address to the matching hardware address. An IP address is `resolved` when matched to the right MAC address. 
* Address Resolution is local to a network 
* ARP (Address Resolution Protocol) encodes an IP address of the intended recipient in a broadcast message for the entire local network to allow the recipient to respond with its MAC address. 
> FF:FF:FF:FF:FF:FF for the Ethernet broadcasts and 255.255.255.255 for the IP broadcasts 

> When the broadcast is sent, the target MAC will be all zeros, and the Broadcast MAC will be all Fs.
 
> MAC Addresses are always 6 bytes in length, and IP addresses are 4 bytes. 

> 8 bits make up 1 byte. All hexadecimal characters represent 4 bits, so two hexadecimal characters are 1 byte.

**ARP Order of Request**
1. ARP begins when a source device needs to send a message to another IP address. 
2. Must decide if the destination device is on the local or distant network. 
3. If local, broadcast occurs asking for destination MAC using the IP address. 
4. If distant, broadcast occurs asking for MAC of default gateway's/router's IP. 

## ARP Format Video

## ARP Caching Video

## ARP Ethernet Video

## ARP Spoofing Video

## ARP Spoofing Prevention Video

