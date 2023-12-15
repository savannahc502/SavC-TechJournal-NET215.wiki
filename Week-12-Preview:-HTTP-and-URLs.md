Information on this page may be paraphrased or copied from Champlain College materials. Avoid coping as you may be committing plagiarism. This is for note-taking and academic purposes only.

***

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
  - When the port is missing from an HTTPS URL, client assumes default of the web server is 443. 

_**Web Resources**_: 
* `A web resource is the source of web content, either static or dynamic.` 
* Static file on the web server's filesystem. These files can contain anything:
  - Text Files, HTML Files, Microsoft Word Files, Adobe Acrobat Files, JPEG Image Files, AVI Movie Files, or any other format. 
* Dynamic content resources can generate content. 
  - Content-based on identity, time of day, live image from a camera, trade stocks, search real estate databases, and online stores. 

# URLs Video

_**URIs**_
* Each web server resource has a unique name, so clients can point out what resources they are interested in. `The server resource name is called a uniform resource identifier, or URI`

_**URLs**_
* `The uniform resource locator (URL) is the most common form of URI`
* URLs describe the **_specific location_** of a resource on a **_particular server_**

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/ab7ac119-528c-41ad-b42f-5f748ba791f7)

_**The Three Parts of a URL**_
1. Scheme: describes the protocol used to access the resource. This is usually the HTTP protocol (http://)
2. Hostname: The second part gives the server's internet address (www.google.com)
3. Resource Path: The rest names a resource on the web server (/drive/folders...)

_**Absolute and Relative Paths**_
* **Absolute Paths** always include the domain name of the website, including http://www
  - http://www.mysite.com
  - http://www.mysite.com/graphics/image.png
* Relative Paths only point to a file or a file path
  - index.html
  - /graphics/image.png

_**Relative Paths**_
* When a user clicks a relative path, the browser takes them to that location on the current site
  - Because of this, you can only use relative paths when linking pages or files within your site, and you must you absolute paths if you're linking to a location on another website. 

_**Understanding "Web Roots"**_
* Paths in URLs are not the same as full file system paths on the server
  - They start at the "web root" directory
* Web Root Directory
  - The folder which web server software use to publish web resources
  - For example, in Apache on Linux it is often /var/www/html
  - In IIS for Windows it is often c:\InetPub

Example:
* URL: http://test.com/cncs/cyber.html
  - cncs is a folder
  - cyber.html is the file (resource)
  - On an Apache server, cyber.html could be found in /var//www/html
  - On an IIS Server, cyber.html could be found in c:\InetPub\cncs\cyber.htm

***

# Week 12 Preview Quiz Notes 
* HTTP relies on TCP/IP for reliable, connection-oriented transmission
* The domain name system is used in TCP/IP protocols to resolve domain names -- this means that DNS servers can translate the domain name [www.npr.org ](http://www.npr.org/)Links to an external site. to the IP address it belongs to. Additionally, the port number of the web server is assumed to be 80 for HTTP and 443 for HTTPS, so the browser will assume https://www.npr.org:443/
* https://www.champlain.edu/academics/undergraduate-academics/majors-and-concentrations/computer-networking-and-cybersecurity
  - https:// = Scheme
  - www.champlain.edu = Server Address
  - /academics/undergraduate-academics/majors-and-concentrations/computer-networking-and-cybersecurity = Web Resource
* Paths that include the domain name of a site are paths.
* Paths that only point to a file or a file path are paths