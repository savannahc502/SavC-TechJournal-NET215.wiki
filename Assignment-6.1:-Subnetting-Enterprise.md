Goal: Create a subnet table using the information below: 
* Wifi Network: 1400 Nodes
* Central Office: 1100 Nodes
* East Wing: 615 Nodes
* West Wing: 550 Nodes
* Telecommuter VPN Pool: 100 Nodes
* Use 10.9.0.0/16 as the address space


Personal Tips
* /24 = 255.255.255.255 = 254 usable hosts (256 total). Knowing this can help figure everything else out. 


| Location | CIDR | Mask | Network Address | First Usable IP | Last Usable IP | 
| -------- | ---- | ---- | --------------- | --------------- | -------------- | 
| M. Hospital | /22 | 255.255.252.0 | 10.18.0.0 | 10.18.0.1 | 10.18.3.254 | 
| P. Wireless | /22 | 255.255.252.0 | 10.18.4.0 | 10.18.4.1 | 10.18.7.254 | 
| C. Health Center | /23 | 255.255.254.0 | 10.18.8.0 | 10.18.8.1 | 10.18.9.254 | 
| O.P. Clinic | /24 | 255.255.255.0 | 10.18.10.0 | 10.18.10.1 | 10.18.10.254 | 
| R.C. North | /26 | 255.255.255.192 | 10.18.11.0 | 10.18.11.1 | 10.18.11.62 | 
| R.C. South | /26 | 255.255.255.192 | 10.18.11.64 | 10.18.11.65 | 10.18.11.126 | 