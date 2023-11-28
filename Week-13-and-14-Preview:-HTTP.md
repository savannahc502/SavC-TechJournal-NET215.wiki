Information on this page may be paraphrased or copied from Champlain College materials. Avoid coping as you may be committing plagiarism. This is for note-taking and academic purposes only.

***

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

HTTP Start Lines
* For requests, this is the _**method**_ we will use to send data to the server
  - Mostly applies when we're sending data to a site
    - Translation: If we're not sending form data, we use GET
  - GET: Sends data within the message URL
  - POST: Sends data within the body of the message 
* Post messages are slightly more secure:
  - GET can be cached, POST messages are not
  - GET remains in the browser history, POST does not
  - GET has length restrictions, POST does not 


For Response Messeges, HTTP Start Lines will include the status code indicating the result of our request. See the table below: 

| Status Code | Category | 
| ----------- | -------- | 
| 1XX | Informational | 
| 2XX | Successful | 
| 3XX | Redirection | 
| 4XX | Client Server | 
| 5XX | Server Error |

Important Specific Reponse Status Codes:
* 200: Request Successful
* 301: Site has moved (often for switch to HTTPS)
* 304: Page not modified since last request
* 400: Malformed request from client
* 401: Client not authorized to view page
* 403: Client forbidden from viewing page
* 404: Page not found on server
* 500: Internal error on server 

# HTTP GET vs. Post Video

Basic Layers of HTTP Messages:
1. Start Line
   - Request: Method such as GET, Head...
   - Response: Status Code
2. Headers
3. Body
   - Typically Response Only
   - POST is a request that uses the body

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/0aa4953a-a466-46fa-a53a-fa2d16833e47)
 
WebForms: 
* A webform, web form or HTML form on a web page allows a user to enter data that is:
  - Proccessed by a script in the browser (client-side)
  - Or sent to a server for processing (server-side)
* Forms are enclosed in the HTML <form> tag
  - This tag specifies the communication endpoint the data entered into the form should be submitted to
  - and the method of submitting the data, GET and POST

Sample Form:

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/0ef467ae-60b7-45c3-95a2-5b4a8be84381)

GETs and POSTs 
* GET: sends form data to the server in the URL
  - Passes them as key/value Paris following in the "Query String" (after the ?)
  - For example:
    - GET test/demo_form.asp**?first_name=adam&last_name=goldstein** HTTP/1.1 Host:demo-site.com
* POST: sends the data in the **body** of the request
  - For example:
    - POST /test/demo_form.asp HTTP/1.1 > Host:demo-stie.com > **first_name=adam&last_name=goldstein**

The Impact of Using the Different Methods:
* GET:
  - GET requests can be cached 
  - GET requests remain in the browser history
  - GET requests can be bookmarked
  - GET requests should never be used when dealing with sensitive data
  - GET requests have length restrictions 
* POST
  - POST requests are never cached 
  - POST requests do not remain in the browser history
  - POST requests cannot be bookmarked 
  - POST requests have no restrictions on data length 
    - Typically better for HTML forms

```
HTML Form from the other slide…
<html>
<body>
	<form action="welcome_get.php" method="get">
	    Name: <input type="text" name="name"><br>
	    E-mail: <input type="text" name="email"><br>
	    <input type="submit">
	</form>
 </body>
</html>
Upon submit: 
	GET welcome_get.php?name=adam&email=ag@test.com HTTP/1.1

PHP Script “welcome_get.php”
<html>
<body>
Welcome <?php echo $_GET["name"]; ?><br>
Your email address is: <?php echo $_GET["email"]; ?>
</body>
</html>

```

Useful Comparison Table:

![image](https://github.com/savannahc502/SavC-TechJournal-NET215/assets/113316987/27bc3c36-e63e-48d6-b2f2-986aa21fdd42)

