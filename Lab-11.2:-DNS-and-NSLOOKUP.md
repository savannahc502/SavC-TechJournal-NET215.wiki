# LAB 11-2: DNS and NSLOOKUP

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/6bda022c-9adb-4f86-8a96-9c7e3b7a471f)
* `nslookup` can be a simple command to query a name server 
* nslookup also has an interactive mode. Just type "nslookup" and hit enter. 
* In interactive mode, you can set specific parameters - like the type of Resource Records you want to query (the default are A records).
  * This is done through the "set type=" syntax 
    * for example, `set type=ns`
* Just enter a period "." in the terminal. This will show you all of the ROOT Zone servers
  * Enter the code for any TLD (Top-Level-Domain) (e.g. edu) with a period after the code (for example, "com." or "edu.") > That will give you the TLD servers for that TLD
> The example above shows this with the TLD of rugby

***

_**MX Records**_
* MX Records are the Resource records that provide the hostname of the mail servers for a domain. 
  * Whatever comes after the @, has to ultimately resolve to an IP address of a mail server
  * `set type=mx`
  * `Don’t forget the trailing period`

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/bd222d64-d0db-45ee-854a-e6bde1d966b1)

**_Querying Specific DNS Servers_**
* It is possible to use nslookup to query DNS servers other than your local one
  * Type "server 8.8.8.8"  (no ='s sign") > this will allow you to query Google's Public DNS
    * Try some resolutions, and you should see that 8.8.8.8 is the responding server

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/1ae845c4-c04f-4dda-b61c-a0c2ce5689ae)


_**Using "Quad 9" DNS**_
* Quad9 is a free, public, recursive DNS server that blocks against known malicious domains
* Run through a non-profit and no personal information is collected
* Malicious domains are continually updated based on malware analysis, compromised web servers, phishing and malware download sites...

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/b39ebf41-3b8b-4fc8-afc8-4f8aa6006042)

* Use nslookup and set your query to use the 9.9.9.9 server
* Now, try and resolve isitblocked.org again - it should come back as "Non-Existent

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/ebbcf49e-2edb-4250-943a-1cbd88737ff0)