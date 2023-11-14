# HTTP Messages Video

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/9dcef12f-3165-4278-a7c8-644ca745278e)
* HTTP Messages are static and fall into two categories: `request messages` and `response messages` 
  * Request messages request an action from a web server
  * Response messages carry results of a request back to a client 

HTTP Request and Response Message Structure:
* **Start Lines**: The beginning of every HTTP message
  - Requests: Tell the server what to do
  - Responses: Tell the client what happened
* **Headers**: Important metadata about the message
  - Sent in the form "name: value"
* **Content**: The content being returned to the client 

Example HTTP Request Message: 

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/b52acf49-07aa-4766-97cb-97b8821e3816)

HTTP Messages
* Some Important `Request Headers`: 
  - Host: the domain name the browser is looking for
    - Servers may host multiple sites under the same IP, so they need to know which one you're looking for!
  - User-Agent: Information about the requestor
    - Browser data, OS data, system language
    - Used by servers to tailor their response based on the client
  - Referer: What page are you coming from? 
  - If-Modified-Since: If the page has not changed since this date, we can used the cached version on the client 

Example HTTP Response Message: 

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/bd8875b6-0b98-40b3-8017-a56a7e3f8f2a)

HTTP Message
* Some Important `Response Headers`: 
  - Cache-Control: If (and how long) to cache page on client
  - Content-Type: The type of content being returned
    - Used by clients to decide what program to display the data
  - Last-Modified: When the page was last modified
    - If before data from If-Modified-Since, use cached page instead 

# HTTP Status Codes Video

