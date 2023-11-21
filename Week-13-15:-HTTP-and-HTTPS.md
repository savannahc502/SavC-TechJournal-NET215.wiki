# Lab 14-1: HTTP Status Code

Using Telnet:
* With admin privileges, enable Windows telnet client: 
  - Apps and Features Settings > Programs and Features > Turn Windows features on or off > select Telnet Client
  - Now, should be able to run telnet in a cmd box
* You can also use PuTTY:
  - Click on other to get the Telnet option
* Use an ubuntu CLI

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/37cba9e7-a867-495e-a03f-ae02ecae50d0)

NOTE: Both will close after a short while, so you have to type fast! Sometimes you may not be able to see what you're typing, which can be extra difficult. 


![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/26cead2d-e852-4c60-bfd0-bc81acc63654)
* GET /test.html HTTP/1.1 
* Host:jasonoreeves.com

***

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/c60f4d63-8b97-4a12-ac6d-bd765c5bbf2a)
* Create a 404 error by requesting a page that does not exist on the server (like test1 instead of test).
* 404 = URI error

***

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/6214ddc8-de0c-40cd-ba0a-aa4714f34e96)
* Create a 400 error by requesting a service that does not exist on the server
  - In this, I wrote "GOT" instead of "GET"  


***

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/50c2e2fc-0822-4806-b8c7-cdf940b28fbb)
* A 403 error is when the client requesting the HTTP page deos not have permission to access the information. For this request, I typed “GET /forbidden.html HTTP/1.1” followed by Host:jasonoreeves.com. 


# Lab 14-2: GET and POST


