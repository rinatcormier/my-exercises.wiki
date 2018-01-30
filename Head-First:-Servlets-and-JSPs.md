## What is the HTTP protocol?
HTTP runs on top of TCP/IP. If you're not familiar with those networking protocols, here's the crash course: TCP is responsible for making sure that a file sent from one network node to another ends up as a complete file at the destination, even though the file is split into chunks when it's sent. IP is the underlying protocol that moves/routes the chunks (packets) from one host to another on their way to the destination. HTTP, then, is another network protocol that has  Web-specific features, but it depends on TCP/IP to get the complete request and response from one place to another. The structure of an HTTP conversation is a simple **Request/Response** sequence; a browser _requests_, and a server _responds_.

### HTML is part of the HTTP response
An HTTP response can _contain_ HTML. HTTP adds header information to the top of whatever content is in the response (in other words, the _thing_ coming back from the server). An HTML browser uses that header info to help process the HTML page. Think of the HTML content as data pasted inside an HTTP response.

### Anatomy of an HTTP response, and what the heck is a "MIME type"?
An HTTP response has both a header and a body. The header info tells the browser about the protocol being used, whether the request was successful, and what kind of content is included in the body. The body contains the contents (for example, HTML) for the browser to display.  

The content-type response header's value is known as a MIME type (_Content-Type: text/html_). The MIME type tells the browser what kind of data the browser will know how to render it. Notice that the MIME type value relates to the values listed in the HTTP request's "Accept" header.

![How servlet process request](https://image.ibb.co/iom4EG/how_servlet_processes_requests.png)

## Session management
The HTTP protocol uses _stateless_ connections. The client browser makes a connection to the server, sends the request, gets the response, and closes the connection. In other words, the connection exists for only a _single_ request/response.

_Because_ the connections don't persist, the Container doesn't recognize that the client making a second request is the same client from a previous request. As far as the Container's concerned, **each request is from a new client**.

### The client needs a unique session ID
The idea is simple: on the client's first request, the Container generates a unique session ID and gives it back to the client with response. _**The client sends back the session ID with each subsequent request**_. The Container sees, the ID, finds the matching session, and associates the session with the request.

### How do the Client and Container exchange Session ID info?
Somehow, the Container has to get the session ID to the client as part of the response, and the client has to send back the session ID as part of the request. The simplest and most common way to exchange the info is through _cookies_.

![Cookies](https://image.prntscr.com/image/SRdB67SlQIusaqPaHOqXpA.png)
![Cookies](https://image.prntscr.com/image/1ULoRVerSYWzfUtFA-jh8g.png)

### A client with cookies disabled will ignore "Set-Cookie" response headers
If a client doesn't accept cookies, you won't get an exception. No bells and sirens going off to tell you that your attempt to have a session with this client went wrong. No, it just means the client ignores your attempt to set a cookie with the session ID. In your code, if you do NOT use URL rewriting, it means that getSession() will always return a NEW session (i.e. one that always returns "true" when you call isNew() on it). The client simply never sends back a request that has a session ID cookie header.

### Can I use cookies for other things, or are they only for sessions?
Although cookies _were_ originally designed to help support session state, you _can_ use custom cookies for other things. Remember, a cookie is nothing more than a little piece of data (a name/value String pair) exchanged between the client and server. The server _sends_ the cookie to the client, and the client _returns_ the cookie when the client makes another request. **One cool thing about cookies is that the _user_ doesn't have to get involved - the cookie exchange is automatic (assuming cookies are enabled on the client, of course).** By default, a cookie lives only as long as a session; once the client quits his browser, the cookie disappears. That's how the "JSESSIONID" cookie works. **But you can tell a cookie to stay alive even AFTER the browser shuts down.**

## Session migration
_**Only HttpSession objects (and their attributes) move from one VM to another.**_ There is one ServletContext _per VM_. There is one ServletConfig _per servlet_, _per VM_. _**But there is only one HttpSession object for a given session ID per web app, regardless of how many VM's the app is distributed across.**_
![The Beer Web App distributed across two VMs](https://image.prntscr.com/image/blwtJZ0oSGSWzWGiNucoog.png)

### Session migration in action
How an app server vendor handles clustering and web app distribution varies with each vendor, and there's no guarantee in the J2EE spec that a vendor has to support distributed apps. But the picture here gives you a high-level idea of how it works. The key point is that while other parts of the app are _replicated_ on each node/VM, the session objects are _moved_. And that _is_ guaranteed. In other words, if the vendor _does_ support distributed apps, the the Container is _required_ to migrate sessions across VMs. And that includes migrating session attributes as well.
![Session migration in action](https://image.prntscr.com/image/VHsSIom_TxqxSiSGAhGqkw.png)
![Session migration in action](https://image.prntscr.com/image/oQXWFxxfSeiLREf44qqJkA.png)
![Session migration in action](https://image.prntscr.com/image/RzuVdQTqRS_iaYGz8GrZfA.png)
![Session migration in action](https://image.prntscr.com/image/1ie-WLtNSv64yOiwKldhrQ.png)

### HttpSessionActivationListener lets attributes prepare for the big move...
Since it's _possible_ that an HttpSession can migrate from one VM to another, the spec designers thought it would be nice if someone bothered to tell the attributes within the session that they, too, were about to move. That way the attributes can make sure they'll survive the trip.

**If all your attributes are straightforward Serializable objects that don't care where they end up, you'll probably never use this listener.** In fact, we're guessing 95.324% of all web apps never use this listener. But it's there if you need it, and the most likely use of this listener is to give attributes a chance to make their instance variables ready for Serialization.

### Session migration and Serialization
**A Container is required to migrate Serializable attributes** (which assumes that all instance variables within the attribute are either Serializable or null).

**But a Container is not required to use Serialization** as the means for migrating the HttpSession object!

What does this mean to you? **Simple: make sure your attribute class types are Serializable and you never have to worry about it**. But if they're _not_ Serializable (which could be because one of the attribute object's instance variables is not Serializable), have your attribute object class implement HttpSessionActivationListener and use the activation/passivation callbacks to work around it.

## Web app security
As a web application developer you need to protect your web site. There are three main kinds of _bad guys_ you need to watch out for: **Impersonators, Upgraders,** and **Eavesdroppers.** **Eavesdroppers** can be the worst. Not only are they trying to scam your _web app_, but they can burn some of your good _clients_ too. A double hit. If an eavesdropper is successful, he'll swipe your client's credit card information and charge up a storm.

### The Big 4 in servlet security
As far as the servlet specification is concerned, servlet security boils down to four main concepts: **authentication, authorization, confidentiality,** and **data integrity.**

### The security "realm"
Unfortunately, _**realm**_ is yet another overloaded term in the security world. As far as the servlet spec is concerned, a _**realm**_ is a place where _**authentication**_ information is stored. When you're testing your application in Tomcat, you can use a file called "tomcat-users.xml" (located in tomcat's _conf_ directory, NOT within webapps). That on "tomcat-users.xml" file applies to ALL applications deployed under web-apps. It's commonly known as the _**memory realm**_ because Tomcat reads this file into memory at startup time. While it's great for testing, it's not recommended for production. For one thing you can't modify its contents without restarting Tomcat.

### Authentication
There are four types of authentication the Container can provide, and the _main_ difference between them is, "How securely is the name and password info transmitted?"

### The FOUR authentication types
**BASIC** authentication transmits the login information in an encoded (_not encrypted_) form. That might _sound_ secure, but you probably already know that since the encoding scheme (**base64**) is really well known, BASIC provides very weak security.
**DIGEST** authentication transmits the login information in a more secure way, but because the encryption mechanism isn't widely used, J2EE containers aren't required to support it. For more info on DIGEST authentication, check out the IETF RFC 2617 (www.ietf.org/rfc/rfc2617.txt).
**CLIENT-CERT** authentication transmits the login information in an extremely secure form, using Public Key Certificates (PKC). The downside to this mechanism is that your clients need to have a certificate before they can login to your system. It's fairly rare for consumers to have a certificate, so CLIENT-CERT authentication is used mainly in business to business scenarios.  

The three types above - BASIC, DIGEST, and CLIENT-CERT - all use the browser's standard pop-up form for inputting the name and password. But the fourth type, FORM, is different.
**FORM** authentication lets you create your own custom login form out of anything that's legal HTML. But... of all four types, the form-based info is transmitted in the least secure way. The username and password are sent back in the HTTP request, with _no_ encryption.

### Summary of Authentication types
![Summary of Authentication types](https://image.prntscr.com/image/o0hGP076RbCaNWcPKc6Apg.png)
