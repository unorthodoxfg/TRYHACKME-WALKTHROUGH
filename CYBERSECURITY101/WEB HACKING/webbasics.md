# webbasics

---
type: webhacking
---

**Front End**
- considered similiar to surface of the planet
- user interact with it and use a number of technologies such as html,css and javascript

1. HTML (Hypertext Markup Language)
-  foundational aspect of web applications
-  set of instruction or code that instruct web browser on what to display and how to display it
-  could e compared to simple organism living on the planet

2. CSS (Cascading Style Sheet)
-  describes a standard appearance
-  such as certain colours,types of text, and layout

3. JS (JavaScript)
-  web application front end  enables more complex activity in web browser
-  more advanced set of instruction that allows choices and decision to be made on what to display
-  can be considered the brain of an advanced organism

**Back End**
-  The Back End of a web application is things you don’t see within a web browser but are important for the web application to work.

1. database
-  where information can be stored,modified and retrieved
-  a web application may want to store and retrieve information about a visitors preferences

2. infrastructure
-  web applicants such as web servers,application server,storage,networking devices,other software

3. WAF ( web application firewall)
-  optional component for web application
-  it helps filter out dangerous request away from the Web Server
-  provide element of protection 

**URL (Uniform Resource Locator)**
- web address that lets you access all kinds of online content
- wether webpage,a video,a photo or other media

--anatomy of URL--

![alt text](screenshot/image1.png)

- url is being made up of several part,each playing different roles

-- Scheme --
- protocol used to access the website
- most common are HTTP ( Hypertext Transfer Protocol) and HTTPS ( Hypertext Transfer Protocol) and HTTPS ( Secured )
- HTTPS are used for added protection

-- User --
- Some URLs can include a user’s login details (usually a username) for sites that require authentication
- happens mostly in URLs that need credentials to access certain resources.
- it’s rare nowadays because putting login details in the URL isn’t very safe
- it can expose sensitive information, which is a security risk.

-- Host/Domain --
- host or domain is the most important part of the URL because it tells you which website you’re accessing. 
- Every domain name has to be unique and is registered through domain registrars
- From a security standpoint, look for domain names that appear almost like real ones but have small differences (this is called typosquatting)
- These fake domains are often used in phishing attacks to trick people into giving up sensitive info.

-- Port --
- port number helps direct your browser to the right service on the web server
- It’s like telling the server which doorway to use for communication.
- Port numbers range from 1 to 65,535, but the most common are 80 for HTTP and 443 for HTTPS

-- Path -- 
- The path points to the specific file or page on the server that you’re trying to access
- like a roadmap that shows the browser where to go
- Websites need to secure these paths to make sure only authorised users can access sensitive resources

-- Query String --
- The query string is the part of the URL that starts with a question mark 
- often used for things like search terms or form inputs
- users can modify these query strings, it’s important to handle them securely to prevent attacks like injections, where malicious code could be added.

-- Fragment --
- fragment starts with a hash symbol (#) and helps point to a specific section of a webpage
- like jumping directly to a particular heading or table
- Users can modify this too, so like with query strings, it’s important to check and clean up any data here to avoid issues like injection attacks

**HTTP MESSAGES**
- HTTP messages are packets of data exchanged between a user (the client) and the web server
- messages are very important for understanding how web applications work 
- because they show how users' requests and the server's responses are communicated
- Imagine an example of an HTTP Request and an HTTP Response, where you can see key parts like the method, URL, headers, and status codes. These are what make the client-server interaction possible.

-- Type of HTTP messages --
1. HTTP Requests: Sent by the user to trigger actions on the web application.
2. HTTP Responses: Sent by the server in response to the user’s request.

![alt text](screenshot/image2.png)

-- StartLine --
- The start line is like the introduction of the message
- It tells you what kind of message is being sent—whether it's a request from the user or a response from the server
- This line also gives important details about how the message should be handled.

-- Headers --
- Headers are made up of key-value pairs that provide extra information about the HTTP message
- They give instructions to both the client and the server handling the request or response
- These headers cover all sorts of things, like security, content types, and more, making sure everything goes smoothly in the communication.

-- Empty Line --
- The empty line is a little divider that separates the header from the body
- It’s essential because it shows where the headers stop and where the actual content of the message begins.
- Without this empty line, the message might get messed up, and the client or server could misinterpret it, causing error

-- Body --
- The body is where the actual data is stored
- Body might include data the user wants to send to the server
- In a response, it’s where the server puts the content that the user requested (like a webpage or API data).

**HTTP REQUEST**
