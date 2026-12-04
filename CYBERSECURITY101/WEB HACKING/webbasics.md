---
type: webhacking
---

# Web Application Basics

## 1. Front End

The front end is the part of a web application that users interact with. It is commonly built with HTML, CSS, and JavaScript.

### HTML

HyperText Markup Language (HTML) provides the structure and content of a web page. It uses elements and tags to instruct the browser on what to display.

### CSS

Cascading Style Sheets (CSS) control the visual appearance of HTML elements, including colours, fonts, spacing, and layout.

### JavaScript

JavaScript adds interactive and dynamic behaviour to a web page. It can update content and make decisions based on user actions or application logic.

## 2. Back End

The back end contains server-side components that are not directly visible in the browser but are required for the application to operate.

### Database

A database stores, modifies, and retrieves application data, such as account details and user preferences.

### Infrastructure

Common infrastructure components include:

- Web servers
- Application servers
- Storage
- Networking devices
- Supporting software

### Web Application Firewall

A Web Application Firewall (WAF) is an optional security component that filters potentially dangerous requests. It helps protect the web server and application from malicious traffic.

## 3. URLs

A URL (Uniform Resource Locator) is a web address used to identify and access resources such as webpages, images, videos, and API endpoints.

![URL anatomy](screenshot/image1.png)

### URL Components

| Component | Purpose |
|---|---|
| Scheme | Specifies the protocol used to access the resource. |
| User | May contain login information, although this is uncommon and insecure. |
| Host | Identifies the website or server. |
| Port | Specifies the network port used to communicate with the server. |
| Path | Identifies a specific resource or page. |
| Query string | Sends search terms or form values after `?`. |
| Fragment | Points to a section of the page after `#`. |

#### Scheme

Common schemes include:

- `http://` - HyperText Transfer Protocol
- `https://` - HTTP Secure

HTTPS encrypts communication and provides protection against interception.

#### User

Some URLs may contain login information, usually a username. This is uncommon and insecure because credentials in a URL may appear in logs or browser history.

#### Host or Domain

The host identifies the website or server being accessed.

Domain names are unique and are registered through domain registrars.

**Typosquatting** uses a malicious domain that resembles a legitimate domain with a small spelling difference. These domains are commonly used in phishing attacks.

#### Port

The port identifies the network port used by the server.

| Protocol | Default Port |
|---|---:|
| HTTP | `80` |
| HTTPS | `443` |

Valid port numbers range from `1` to `65,535`.

#### Path

The path identifies a specific resource or page on the server. Sensitive resources should be protected by authentication and access controls.

#### Query String

The query string begins after `?` and commonly contains search terms or form values:

```text
/search?q=web
```

Query values should be validated and safely encoded to help prevent injection attacks.

#### Fragment

The fragment begins after `#` and points to a specific section of a webpage. It is not normally sent to the server.

## 4. HTTP Messages

HTTP messages are packets of data exchanged between a client and a web server.

| Message | Purpose |
|---|---|
| HTTP request | Sent by the client to request or change a resource. |
| HTTP response | Sent by the server in reply to a request. |

![HTTP message example](screenshot/image2.png)

### Structure of an HTTP Message

An HTTP message contains:

1. **Start line**
   - In a request, it contains the method, path, and HTTP version.
   - In a response, it contains the HTTP version, status code, and reason phrase.
2. **Headers**
   - Key-value pairs that provide additional information.
3. **Empty line**
   - Separates the headers from the body.
4. **Body**
   - Contains data sent with the message.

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
| `HEAD` | Returns response headers only. |
| `OPTIONS` | Lists communication options for a resource. |
| `TRACE` | Performs a diagnostic loop-back request. |
| `CONNECT` | Establishes a tunnel, commonly used for HTTPS. |

### Security Considerations

- Validate and sanitize all user input.
- Protect against SQL injection and cross-site scripting (XSS).
- Do not place passwords or tokens in URLs or `GET` requests.
- Restrict `PUT`, `PATCH`, and `DELETE` operations to authorised users.
- Disable unsafe or unnecessary HTTP methods.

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

The body is commonly used in `POST` and `PUT` requests to send data to the server. The `Content-Type` header identifies the body's format.

### URL-Encoded Data

**Content-Type:** `application/x-www-form-urlencoded`

- Represents data as key-value pairs.
- Separates multiple pairs with `&`.
- Percent-encodes special characters.

**Example:**

```text
key1=value1&key2=value2
```

![URL-encoded request example](screenshot/image5.png)

### Multipart Form Data

**Content-Type:** `multipart/form-data`

- Sends multiple data blocks in one request.
- Separates blocks with a boundary defined in the request header.
- Supports binary data, including file and image uploads.

![Multipart form-data example](screenshot/image6.png)

### JSON

**Content-Type:** `application/json`

- Uses JavaScript Object Notation.
- Represents data as name-value pairs inside curly braces.
- Separates pairs with commas.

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

The first line of an HTTP response is the status line:

```http
HTTP/version Status-Code Reason-Phrase
```

It contains:

1. **HTTP version**
2. **Status code** - A three-digit number describing the result.
3. **Reason phrase** - A short human-readable explanation.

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

HTTP response headers are key-value pairs included with the server's response. They provide information about the response and tell the client how to handle it.

![HTTP response headers](screenshot/image9.png)

### Required Response Headers

| Header | Purpose | Example |
|---|---|---|
| `Date` | Indicates when the server generated the response. | `Date: Fri, 23 Aug 2024 10:43:21 GMT` |
| `Content-Type` | Identifies the response format and character set. | `Content-Type: text/html; charset=utf-8` |
| `Server` | Identifies the server software. This information may be removed or obscured for security. | `Server: nginx` |

### Common Response Headers

| Header | Purpose | Example |
|---|---|---|
| `Set-Cookie` | Sends a cookie to the client for storage and use in future requests. | `Set-Cookie: sessionId=38af1337es7a8` |
| `Cache-Control` | Controls how the response may be cached and for how long. | `Cache-Control: max-age=600` |
| `Location` | Specifies the destination of a redirect response. | `Location: /index.html` |

For secure session cookies, consider flags such as `Secure`, `HttpOnly`, and `SameSite`.

Cache responses containing sensitive information appropriately, for example with `no-cache` or `no-store`.

Validate and sanitize values used in redirect locations. Unvalidated user-controlled redirect destinations can lead to open redirect vulnerabilities.

### Response Body

The response body contains the actual response data, such as HTML, JSON, images, or other media.

Sanitize and escape user-generated content before including it in the response to help prevent injection attacks such as XSS.

## 10. Security Headers

HTTP security headers add protections against attacks including XSS, clickjacking, and MIME-type sniffing.

The [Security Headers](https://securityheaders.io/) service can analyse the security headers exposed by a website.

### Content-Security-Policy

Content-Security-Policy (CSP) provides a way to specify the domains and sources from which the browser may load content.

**Example:**

```http
Content-Security-Policy: default-src 'self'; script-src 'self' https://cdn.tryhackme.com; style-src 'self'
```

| Directive | Purpose |
|---|---|
| `default-src 'self'` | Allows content only from the current website by default. |
| `script-src 'self' https://cdn.tryhackme.com` | Allows scripts from the current website and TryHackMe's CDN. |
| `style-src 'self'` | Allows stylesheets only from the current website. |

The `self` keyword represents the same origin as the website.

### Strict-Transport-Security

HTTP Strict Transport Security (HSTS) ensures that browsers connect to the website over HTTPS.

**Example:**

```http
Strict-Transport-Security: max-age=63072000; includeSubDomains; preload
```

| Directive | Purpose |
|---|---|
| `max-age` | Sets the HSTS duration in seconds. |
| `includeSubDomains` | Applies the HSTS policy to subdomains. |
| `preload` | Allows the website to be submitted for inclusion in browser preload lists. |

Preload lists allow browsers to enforce HTTPS before a user's first visit.

### X-Content-Type-Options

The `X-Content-Type-Options` header prevents browsers from guessing or sniffing a resource's MIME type.

**Example:**

```http
X-Content-Type-Options: nosniff
```

`nosniff` instructs the browser to use the declared `Content-Type` instead of guessing a MIME type.

### Referrer-Policy

`Referrer-Policy` controls how much referrer information the browser sends to another server when the user follows a link or makes a request.

| Policy | Behavior |
|---|---|
| `no-referrer` | Sends no referrer information. |
| `same-origin` | Sends referrer information only for requests to the same origin. |
| `strict-origin` | Sends only the origin while using HTTPS-to-HTTPS connections. |
| `strict-origin-when-cross-origin` | Sends the full URL for same-origin requests and only the origin for cross-origin HTTPS requests. |

**Examples:**

```http
Referrer-Policy: no-referrer
Referrer-Policy: same-origin
Referrer-Policy: strict-origin
Referrer-Policy: strict-origin-when-cross-origin
```
