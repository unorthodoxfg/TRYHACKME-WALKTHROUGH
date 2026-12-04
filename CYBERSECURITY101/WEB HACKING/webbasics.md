---
type: webhacking
---

# Web Application Basics

## 1. Front End

The front end is the part of a web application that users interact with. It typically uses HTML, CSS, and JavaScript.

### HTML (HyperText Markup Language)

- Provides the structure and content of a web page.
- Uses elements and tags to instruct the browser on what to display.

### CSS (Cascading Style Sheets)

- Controls the visual appearance of HTML elements.
- Defines colours, fonts, spacing, layout, and other presentation rules.

### JavaScript

- Adds interactive and dynamic behaviour to a web page.
- Allows the browser to make decisions and update content based on user actions or application logic.

## 2. Back End

The back end contains the server-side components that are not directly visible in the browser but are required for the application to work.

### Database

- Stores, modifies, and retrieves application data.
- A web application may use a database to store user preferences or account information.

### Infrastructure

Common infrastructure components include:

- Web servers
- Application servers
- Storage
- Networking devices
- Supporting software

### WAF (Web Application Firewall)

- An optional security component that filters potentially dangerous requests.
- Helps protect the web server and application from malicious traffic.

## 3. URLs

A URL (Uniform Resource Locator) is a web address used to identify and access resources such as webpages, images, videos, and API endpoints.

![URL anatomy](screenshot/image1.png)

### URL Components

#### Scheme

- Specifies the protocol used to access the resource.
- Common schemes include:
  - `http://` - HyperText Transfer Protocol
  - `https://` - HTTP Secure
- HTTPS encrypts communication and provides protection against interception.

#### User

- Some URLs may contain login information, usually a username.
- This practice is uncommon and insecure because credentials in a URL may be exposed in logs or browser history.

#### Host or Domain

- Identifies the website or server being accessed.
- Domain names are unique and are registered through domain registrars.
- **Typosquatting:** A malicious domain that resembles a legitimate domain with a small spelling difference.
- Typosquatted domains are commonly used in phishing attacks.

#### Port

- Specifies the network port used to communicate with the server.
- The default ports are:
  - `80` for HTTP
  - `443` for HTTPS
- Valid port numbers range from `1` to `65,535`.

#### Path

- Identifies a specific resource or page on the server.
- Sensitive resources should be protected by access controls and authentication.

#### Query String

- Appears after a `?` in the URL.
- Commonly contains search terms or form values.
- It should be validated and encoded securely to prevent injection attacks.
- Example: `/search?q=web`

#### Fragment

- Appears after a `#` in the URL.
- Points to a specific section of a webpage.
- This value is not normally sent to the server.

## 4. HTTP Messages

HTTP messages are packets of data exchanged between a client and a web server.

The two main types are:

- **HTTP request:** Sent by the client to trigger an action or request a resource.
- **HTTP response:** Sent by the server in reply to a request.

![HTTP message example](screenshot/image2.png)

### Structure of an HTTP Message

An HTTP message contains the following parts:

1. **Start line**
   - Introduces the message.
   - In a request, it describes the HTTP method, path, and HTTP version.
   - In a response, it describes the HTTP version, status code, and reason phrase.

2. **Headers**
   - Key-value pairs that provide additional information.
   - Examples include content type, authentication, caching, and security settings.

3. **Empty line**
   - Separates the headers from the body.

4. **Body**
   - Contains the data sent with the message.
   - A request body may contain user input or uploaded data.
   - A response body may contain webpage content or API data.

## 5. HTTP Requests

An HTTP request is sent by a client to a web server to request or change a resource.

![HTTP request example](screenshot/image3.png)

### Request Line

The request line contains:

1. HTTP method
2. URL path
3. HTTP version

**Format:**

```http
METHOD /path HTTP/version
```

**Example:**

```http
GET /login HTTP/1.1
```

### HTTP Methods

| Method | Purpose |
|---|---|
| `GET` | Retrieves data without modifying it. |
| `POST` | Sends data to create or update a resource. |
| `PUT` | Replaces or updates an existing resource. |
| `DELETE` | Removes a resource. |
| `PATCH` | Applies a partial update to a resource. |
| `HEAD` | Returns only response headers, not the body. |
| `OPTIONS` | Lists communication options for a resource. |
| `TRACE` | Performs a diagnostic loop-back request. |
| `CONNECT` | Establishes a tunnel, commonly used for HTTPS. |

### Security Considerations

- Validate and sanitize all user input.
- Protect against SQL injection and cross-site scripting (XSS).
- Do not place passwords or tokens in URLs or `GET` requests.
- Restrict `PUT`, `PATCH`, and `DELETE` operations to authorised users.
- Disable unsafe or unnecessary HTTP methods when they are not required.

## 6. HTTP Versions

| Version | Year | Overview |
|---|---:|---|
| HTTP/0.9 | 1991 | Basic implementation that supported only `GET`. |
| HTTP/1.0 | 1996 | Added headers and support for different content types. |
| HTTP/1.1 | 1997 | Added persistent connections, chunked transfer encoding, and improved caching. |
| HTTP/2 | 2015 | Added multiplexing, header compression, and request prioritisation. |
| HTTP/3 | 2022 | Uses QUIC to improve speed and connection reliability. |

## 7. HTTP Request Headers and Body

![Common request headers](screenshot/image4.png)

The body is commonly used in `POST` and `PUT` requests to send data to the server. The format is identified by the `Content-Type` header.

### URL-Encoded Data

**Content-Type:** `application/x-www-form-urlencoded`

- Represents data as key-value pairs.
- Multiple pairs are separated with `&`.
- Special characters are percent-encoded.

**Example:**

```text
key1=value1&key2=value2
```

![URL-encoded request example](screenshot/image5.png)

### Multipart Form Data

**Content-Type:** `multipart/form-data`

- Sends multiple data blocks in one request.
- Each block is separated by a boundary defined in the request header.
- Supports binary data, including file and image uploads.

![Multipart form-data example](screenshot/image6.png)

### JSON

**Content-Type:** `application/json`

- Uses JavaScript Object Notation.
- Data is represented as name-value pairs inside curly braces.
- Multiple pairs are separated by commas.

**Example:**

```json
{
  "username": "Aleksandra"
}
```

![JSON request example](screenshot/image7.png)

### XML

**Content-Type:** `application/xml`

- Uses opening and closing tags to represent data.
- Tags may be nested.

**Example:**

```xml
<user>
  <name>Aleksandra</name>
</user>
```

![XML request example](screenshot/image8.png)

## 8. HTTP Responses

### Status Line

The first line of an HTTP response is the status line. It contains:

1. **HTTP version**
2. **Status code** - A three-digit number describing the result.
3. **Reason phrase** - A short human-readable explanation.

**Format:**

```http
HTTP/version Status-Code Reason-Phrase
```

### Status Code Categories

| Category | Range | Meaning |
|---|---:|---|
| Informational | `100-199` | The server received part of the request and expects the rest. |
| Successful | `200-299` | The request was processed successfully. |
| Redirection | `300-399` | The resource moved or another action is required. |
| Client Error | `400-499` | The request contains an error or is not authorised. |
| Server Error | `500-599` | The server failed while processing a valid request. |

### Common Status Codes

| Code | Reason Phrase | Meaning |
|---:|---|---|
| `100` | Continue | The server is ready for the remaining request body. |
| `200` | OK | The request succeeded. |
| `301` | Moved Permanently | The resource moved to a new URL. |
| `404` | Not Found | The requested resource could not be found. |
| `500` | Internal Server Error | The server encountered an unexpected error. |

## 9. HTTP Response Headers and Body
- When a web server responds to an HTTP request, it includes HTTP response headers, which are basically key-value pairs
- These headers provide important info about the response and tell the client (usually the browser) how to handle it.
- Picture an example of an HTTP response with the headers highlighted
- Key headers like Content-Type, Content-Length, and Date give us important details about the response the server sends back.

![alt text](screenshot/image9.png)

-- Required Response Header --
- Some response headers are crucial for making sure the HTTP response works properly
-  They provide essential info that both the client and server need to process everything correctly.

1. 