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
- An HTTP request is what a user sends to a web server to interact with a web application and make something happen
- Since these requests are often the first point of contact between the user and the web server, knowing how they work is super important
- especially if you’re into cyber security.

![alt text](screenshot/image3.png)

- Imagine an HTTP request showing the key parts like the method (e.g., GET or POST), path (e.g., /login), and version (e.g., HTTP/1.1)
- These elements make up the basics of how a client (user) communicates with a server.

-- Request Line --
- The request line (or start line) is the first part of an HTTP request and tells the server what kind of request it’s dealing with
- It has three main parts: the HTTP method, the URL path, and the HTTP version.
- Example: METHOD /path HTTP/version

-- HTTP Methods --
- The HTTP method tells the server what action the user wants to perform on the resource identified by the URL path

1. GET
-  Used to fetch data from the server without making any changes
-  Make sure you’re only exposing data the user is allowed to see
-  Avoid putting sensitive info like tokens or passwords in GET requests since they can show up as plaintext.

2. POST
-  Sends data to the server, usually to create or update something. 
-  Always validate and clean the input to avoid attacks like SQL injection or XSS.

3. PUT 
-  Replaces or updates something on the server
-  Make sure the user is authorised to make changes before accepting the request.

4. DELETE
-  Removes something from the server
-  Just like with PUT, make sure only authorised users can delete resources.

5. PATCH 
-  Updates part of a resource.
-  It’s useful for making small changes without replacing the whole thing, but always validate the data to avoid inconsistencies

6. HEAD
-  Works like GET but only retrieves headers, not the full content.
-  It’s handy for checking metadata without downloading the full response.

7. OPTIONS
-  Tells you what methods are available for a specific resource, helping clients understand what they can do with the server.

8. TRACE
-  Similar to OPTIONS, it shows which methods are allowed, often for debugging.
-  Many servers disable it for security reasons.

9. CONNECT
-  Used to create a secure connection, like for HTTPS.
-   It’s not as common but is critical for encrypted communication.

**HTTP VERSION**
1. HTTP/0.9 (1991) The first version, only supported GET requests.
2. HTTP/1.0 (1996) Added headers and better support for different types of content, improving caching.
3. HTTP/1.1 (1997) Brought persistent connections, chunked transfer encoding, and better caching. It’s still widely used today.
4. HTTP/2 (2015)   Introduced features like multiplexing, header compression, and prioritisation for faster performance
5. HTTP/3 (2022)  Built on HTTP/2, but uses a new protocol (QUIC) for quicker and more secure connections

**HTTP REQUEST : HEADER AND BODY**

--Common Request Headers--

![alt text](screenshot/image4.png)

-- Request Body --
- HTTP requests such as POST and PUT, where data is sent to the web server as opposed to requested from the web server, the data is located inside the HTTP Request Body
- The formatting of the data can take many forms, but some common ones are URL Encoded, Form Data, JSON, or XML

1. URL Encoded (application/x-www-form-urlencoded)
-  A format where data is structured in pairs of key and value where (key=value). Multiple pairs are separated by an (&) symbol, such as key1=value1&key2=value2. Special characters are percent-encoded.
 
 ![alt text](screenshot/image5.png)

 2. Form Data (multipart/form-data)
 - Allow multipe data blocks to be sent where each block is separated 
 - The boundary string is the defined header of the request itself. 
 - This type of formatting can be used to send binary data, such as when uploading files or images to a web server.

 ![alt text](screenshot/image6.png)

3. JSON (application/json)
- In this format, the data can be sent using the JSON (JavaScript Object Notation) structure.
-  Data is formatted in pairs of name : value. Multiple pairs are separated by commas, all contained within curly braces { }

![alt text](screenshot/image7.png)

4. XML (apllication/xml)
- In XML formatting, data is structured inside labels called tags, which have an opening and closing.
- These labels can be nested within each other
- You can see in the example below the opening and closing of the tags to send details about a user called Aleksandra.

![alt text](screenshot/image8.png)