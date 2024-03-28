# Lab 14-3: HTTP GET and POST Review

Notes from the review: 
* POST HTTP Methods have the request in the body. 
  - The `:` symbol is used in the header lines, and the rest of the data will be the body. 

```
Accept-Language: en-US,en;q=0.8
name=adam&email=adam%40test.com
```

***
```
<html>
 <head>
 <title> NET 215 GET Sample Form</title>
 </head>
 <body>
     Hello NET 215 Student - Please provide the following for this simple GET form: </br>
 <form action="welcome_get.php" method="get">
     First Name: <input type="text" name="fname"><br>
     Favorite Color: <input type="text" name="color"><br>
     <input type="submit">
 </form>

 </body>
</html>
```
* When the request for the name and color is filled, the request line would look like: `GET /welcome_get.php?fname=Mary&color=blue HTTP/1.1`

***

This looks different if it is a POST request. For example, 
```
<html>
 <head>
 <title> NET 215 POST Sample Form</title>
 </head>
 <body>
     Hello NET 215 Student - Please provide the following for this simple POST form: </br>
 <form action="welcome_post.php" method="post">
     First Name: <input type="text" name="fname"><br>
     Pet’s Name: <input type="text" name="pet"><br>
     <input type="submit">
 </form>

 </body>
</html>
```
* This request start line would be: `POST /welcome_post.php HTTP/1.1`
* The rest of the request would be in the body

