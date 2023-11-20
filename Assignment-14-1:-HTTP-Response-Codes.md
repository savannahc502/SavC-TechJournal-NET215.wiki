Notes on Evaluating HTTP Response Codes: 
* Find the response code in the Error Drop Down under the HTTP Header -- it will be labeled "Status Code"
* Look into the Line-Based Text Data for answers about why the request resulted in an error
  - For error 501, a simple "GOT" instead of "GET" 
* You can also look at the Request section of the HTTP response 
  - For error 400, a typo in the request URI could indicate user synax error that caused the server to be unable to find the correct path. 