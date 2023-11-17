# Lab 12-1 HTTP Capture Class Lab

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/68d7b7a4-1687-48a7-8115-7c2e0e13d853)
* The first line aka the start line of the request was GET /test.html HTTP/1.1\r\n. My workstation is using a GET request for /test.html using HTTP/1.1 version. 

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/23438c70-0273-4464-9841-f3135e0a4365)
* This is the response packet from the server that contains the HTML page. The secret word is Guacamole. 

# Lab 12-2b: Telnet and HTTP Class Activity

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/1013f964-f0e5-4885-a030-f6792839311c)
* Using the telnet 192.168.4.243 80 command, I was able to enter the telnet interface and manually type in the HTTP Message Request Start Line. I then quickly had to type in GET / HTTP/1.1 and  HOST: 192.168.4.243 command (hostname is the IP address since there was no DNS entry in the Kali VM for this web server). This time, the secret word was Avocado. 
