## What is the HTTP protocol?
HTTP runs on top of TCP/IP. If you're not familiar with those networking protocols, here's the crash course: TCP is responsible for making sure that a file sent from one network node to another ends up as a complete file at the destination, even though the file is split into chunks when it's sent. IP is the underlying protocol that moves/routes the chunks (packets) from one host to another on their way to the destination. HTTP, then, is another network protocol that has  Web-specific features, but it depends on TCP/IP to get the complete request and response from one place to another. The structure of an HTTP conversation is a simple **Request/Response** sequence; a browser _requests_, and a server _responds_.

## HTML is part of the HTTP response
An HTTP response can _contain_ HTML. HTTP adds header information to the top of whatever content is in the response (in other words, the _thing_ coming back from the server). An HTML browser uses that header info to help process the HTML page. Think of the HTML content as data pasted inside an HTTP response.

## Anatomy of an HTTP response, and what the heck is a "MIME type"?
An HTTP response has both a header and a body. The header info tells the browser about the protocol being used, whether the request was successful, and what kind of content is included in the body. The body contains the contents (for example, HTML) for the browser to display.  

The content-type response header's value is known as a MIME type (_Content-Type: text/html_). The MIME type tells the browser what kind of data the browser will know how to render it. Notice that the MIME type value relates to the values listed in the HTTP request's "Accept" header.

![How servlet process request](https://image.ibb.co/iom4EG/how_servlet_processes_requests.png)