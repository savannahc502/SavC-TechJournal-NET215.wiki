# HTTP Intro Video

_**Foundations of the Web:**_
1. HTML (HyperText Markup Language): Consistent Formatting of Resources/Documents
2. URLs (Uniform Resource Locator): Addressing scheme to uniquely locate any resource on the web
3. HTTP (HyperText Transfer Protocol): Protocol for exchanging Resources/Documents between systems

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/9381455f-79b9-460e-a22c-ecb9dd1afa89)
* HTTP is a request and response protocol, as diagrammed above
* HTTP relies on [TCP/IP](https://github.com/savannahc502/SavC-TechJournal-NET215/wiki/Week-9-Preview%3A-TCP) for network communications 
  - TCP provides sequence and error checking in a reliable, connection-oriented transmission

_**Simple HTTP Connection**_: 

In TCP, you need the IP address of the server computer and the TCP port number associated with the specific software program running on the server. 
* http:///207.200.83.29:80/index.html
  - IP address 207.200.83.29 on port number 80
* http://www.netscape.com:80/index.html
  - No IP address > hostnames instead can be converted into IP addresses through the Domain Name Service ([DNS](https://github.com/savannahc502/SavC-TechJournal-NET215/wiki/Week-11-Preview%3A-DNS-and-VLANS#dns-intro-video)) 
* http://www.netscape.com/index.html
  - When the port is missing from an HTTP URL, client assumes default of the web server is 80. 

_**Web Resources**_: 
* `A web resource is the source of web content, either static or dynamic.` 
* Static file on the web server's filesystem. These files can contain anything:
  - Text Files, HTML Files, Microsoft Word Files, Adobe Acrobat Files, JPEG Image Files, AVI Movie Files, or any other format. 
* Dynamic content resources can generate content. 
  - Content based on identity, time of day, live image from a camera, trade stocks, search real estate databases, online stores. 

# URLs Video