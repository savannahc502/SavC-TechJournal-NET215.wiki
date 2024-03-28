# Lab 11-1: DNS Decode

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/45bdb1f6-95df-406f-956b-423b2327fa78)
* Client UDP: 49905
* UDP Name Server: 53
  - 4.2.2.1
* DNS Flag Set to One: Recursion Desired
* DNS Record type A, Code 1 is being queried for

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/bfe7d981-f382-4b63-8f22-42401d363cc6)
* Answers returned is 5
* The local name server should cache the IPs for microsoft.com for 302 seconds
* Recursive query was requested and offered. 

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/ba391fb6-55ac-4c2f-9ca7-adca7719e8c0)
* Where to find the DNS ID Number (Transaction ID) --> will be same for both query and response

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/13d95b0f-7ce2-405f-b656-4835d8f9bcc0)
* Queries can be for things other than A record

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/55d05ab6-e227-44bc-89a5-ecc853e414f8)
* Sometimes no DNS record will be found
