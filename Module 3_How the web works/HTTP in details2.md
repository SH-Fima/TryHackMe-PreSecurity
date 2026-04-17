# Task 1

# HTTP vs HTTPS

## What is HTTP? (HyperText Transfer Protocol)
- HTTP is the protocol used whenever you **view a website**.
- Developed by **Tim Berners-Lee** and his team between **1989-1991**.
- It is a **set of rules** for communicating with **web servers**.
- Used for transmitting **webpage data**, including:
  - HTML
  - Images
  - Videos
  - Other resources

  ## What is HTTPS? (HyperText Transfer Protocol Secure)
- HTTPS is the **secure version of HTTP**.
- **Data is encrypted**, which:
  - Prevents others from seeing the data you are sending or receiving.
  - Ensures you are communicating with the **correct web server**.
  - Protects against impersonation or man-in-the-middle attacks.

  ## Key Differences
| Feature        | HTTP                   | HTTPS                          |
|----------------|----------------------|--------------------------------|
| Security       | Not secure            | Secure (encrypted)            |
| Port           | 80                    | 443                            |
| Data Integrity | None                  | Ensured via SSL/TLS            |
| Trust          | No guarantee of server identity | Guarantees server authenticity |
===========================================================================================

# Task 2
# URL and HTTP Requests

## Accessing a Website
- When you access a website, your browser makes **requests to a web server** for assets such as:
  - HTML
  - Images
  - Videos  
- To tell the browser **how and where** to access these resources, we use **URLs**.

---
## What is a URL? (Uniform Resource Locator)
- A URL is an **instruction on how to access a resource on the internet**.
- Example URL:  http://user:password@tryhackme.com:80/view-room?id=1#task3

### Parts of a URL
| Part         | Example                  | Description |
|--------------|-------------------------|-------------|
| Scheme       | http                    | Protocol to access the resource (HTTP, HTTPS, FTP) |
| User         | user:password           | Optional authentication credentials |
| Host         | tryhackme.com           | Domain name or IP address of the server |
| Port         | 80                      | Port number to connect to (80 for HTTP, 443 for HTTPS, 1-65535 possible) |
| Path         | /view-room              | File name or location of the resource |
| Query String | ?id=1                   | Extra data sent to the requested path (e.g., `/blog?id=1`) |
| Fragment     | #task3                  | Reference to a specific location on the page |

---
## Making a Request
- The simplest request can be just one line:  

GET / HTTP/1.1
- For richer communication, browsers send **headers** containing extra information.

GET / HTTP/1.1
Host: tryhackme.com
User-Agent: Mozilla/5.0 Firefox/87.0
Referer: https://tryhackme.com/

#### Breakdown:
1. `GET / HTTP/1.1` → Using **GET method**, requesting the home page (`/`) with HTTP version 1.1  
2. `Host: tryhackme.com` → Target website  
3. `User-Agent: Mozilla/5.0 Firefox/87.0` → Browser information  
4. `Referer: https://tryhackme.com/` → Page that referred us  
5. Blank line → Signals the **end of the request**

---

HTTP/1.1 200 OK
Server: nginx/1.15.8
Date: Fri, 09 Apr 2021 13:34:03 GMT
Content-Type: text/html
Content-Length: 98

<html>
<head>
    <title>TryHackMe</title>
</head>
<body>
    Welcome To TryHackMe.com
</body>
</html>

Breakdown:

HTTP/1.1 200 OK → HTTP version + status code (200 OK = success)

Server: nginx/1.15.8 → Web server software and version

Date: → Current date and time of server

Content-Type: → Type of data sent (HTML, image, video, etc.)

Content-Length: → Size of the response

Blank line → End of response headers

HTML content → Actual requested page content
==============================================================================
# Task 3

# HTTP Methods
HTTP methods are a way for the **client to indicate the intended action** when making an HTTP request to a web server.

There are many HTTP methods, but the most common ones are **GET** and **POST**. Other methods like **PUT** and **DELETE** are also widely used in web applications and APIs.

---
## GET Request

A **GET request** is used to **retrieve information from a web server**.

Examples:
- Loading a webpage
- Requesting data from an API

Example request:

GET /index.html HTTP/1.1

---

## POST Request

A **POST request** is used to **submit data to a web server**, often to **create new records**.

Examples:
- Submitting a login form
- Creating a new user account
- Uploading data

Example request:

POST /login HTTP/1.1

## PUT Request

A **PUT request** is used to **send data to a server to update existing information**.

Example:
- Updating a user profile
- Replacing existing data on the server

Example request:

PUT /user/1 HTTP/1.1

## DELETE Request

A **DELETE request** is used to **remove information or records from a web server**.

Example:
- Deleting a user account
- Removing a database record

Example request:

DELETE /user/1 HTTP/1.1
=========================================================================================
# Task 4
# HTTP Status Codes

When an HTTP server responds to a request, the **first line of the response contains a status code**.  
This code tells the client **whether the request was successful or if an error occurred**, and sometimes how the client should handle the response.

HTTP status codes are divided into **five categories**.

---

# Status Code Categories

| Range | Category | Description |
|------|------|------|
| 100–199 | Informational Response | The first part of the request has been received and the client should continue sending the request. These codes are not very common today. |
| 200–299 | Success | The request was received and processed successfully. |
| 300–399 | Redirection | The requested resource has moved, and the client should access it from another location. |
| 400–499 | Client Errors | The request contains an error from the client side. |
| 500–599 | Server Errors | The server failed to fulfill a valid request due to an error on the server side. |

---

# Common HTTP Status Codes

Below are some of the **most common HTTP status codes** you will encounter.

| Code | Name | Description |
|------|------|------|
| 200 | OK | The request was completed successfully. |
| 201 | Created | A new resource has been created (e.g., a new user or blog post). |
| 301 | Moved Permanently | The requested page has been permanently moved to a new URL. |
| 302 | Found | Temporary redirect; the resource has temporarily moved to another location. |
| 400 | Bad Request | The request was invalid or missing required parameters. |
| 401 | Not Authorised | Authentication is required to access this resource. |
| 403 | Forbidden | You do not have permission to access this resource. |
| 404 | Page Not Found | The requested page or resource does not exist. |
| 405 | Method Not Allowed | The HTTP method used is not allowed for this resource. |
| 500 | Internal Server Error | The server encountered an unexpected error while processing the request. |
| 503 | Service Unavailable | The server is overloaded or temporarily down for maintenance. |

---

# Helpful Resource

If you are a **visual learner**, you can explore HTTP status codes using:

**http.cat**

This website shows **different HTTP status codes with images of cats**, making them easier to remember.
=========================================================================================================

# Task 5

# HTTP Headers

HTTP headers are **additional bits of data** sent between the client and server during HTTP requests and responses.  

Although **no headers are strictly required**, most websites rely on headers to display and function properly.

---

## 1. Common Request Headers

Request headers are sent **from the client (browser) to the server**.

| Header | Purpose |
|--------|---------|
| **Host** | Some servers host multiple websites. This header tells the server which website you want. Without it, you may get the default website. |
| **User-Agent** | Identifies your browser and version. Helps the server format content correctly for your browser. Some HTML, CSS, or JavaScript features may depend on your browser. |
| **Content-Length** | When sending data (like forms), tells the server how much data to expect so it can verify the request is complete. |
| **Accept-Encoding** | Indicates which compression methods your browser supports (e.g., gzip, deflate) so the server can send smaller data for faster transmission. |
| **Cookie** | Sends stored cookie data to the server, often used for authentication, session tracking, or remembering preferences. |

---

## 2. Common Response Headers

Response headers are sent **from the server back to the client** after a request.

| Header | Purpose |
|--------|---------|
| **Set-Cookie** | Sends information to store on the client, which will be sent back on subsequent requests. Often used for sessions, login tokens, and preferences. |
| **Cache-Control** | Tells the browser how long it can store the content in cache before requesting it again from the server. |
| **Content-Type** | Specifies the type of data being returned (HTML, CSS, JavaScript, Image, PDF, Video, etc.). Helps the browser process the data correctly. |
| **Content-Encoding** | Indicates the compression method used to reduce data size for transmission (gzip, deflate, etc.). |

---

## 3. Key Points

- **Headers enhance communication** between client and server.  
- Request headers give the server **information about the client and request**.  
- Response headers give the client **information about the returned data and how to handle it**.  
- Some headers are essential for **website functionality**, even if not required by the HTTP standard.

---

### Example: Request and Response Headers

**Request:**
GET /index.html HTTP/1.1
Host: example.com
User-Agent: Mozilla/5.0 Firefox/87.0
Accept-Encoding: gzip, deflate
Cookie: sessionid=12345


**Response:**
HTTP/1.1 200 OK
Content-Type: text/html
Content-Encoding: gzip
Cache-Control: max-age=3600
Set-Cookie: sessionid=12345; HttpOnly

# Cookies

- Small data stored by the browser for a website.
- Used to **remember sessions, preferences, and user behavior**.
- Examples:
  - Session key (`sessionid=abc123`) keeps you logged in
  - Language or theme preferences
  - Tracking visited pages or clicks
- Flow:
  1. Server sets cookie: `Set-Cookie: sessionid=abc123`
  2. Browser sends it back: `Cookie: sessionid=abc123`
============================================================================
# Task 3
# Cookies

- Cookies are **small pieces of data stored by a web server on your browser**.  
- Set using the `Set-Cookie` header, and sent back to the server on **every subsequent request**.  
- HTTP is **stateless**, so cookies help the server remember:
  - Who you are (session)
  - Personal settings or preferences
  - Whether you’ve visited the site before  

---

## Common Uses
- **Authentication:** Keep users logged in using a **token** (not a plain password).  
- **Preferences:** Language, theme, layout, etc.  
- **Tracking:** Monitor actions for analytics or personalization.  

---

## Viewing Cookies
1. Open your browser’s **Developer Tools**.  
2. Go to the **Network** tab to see all requests.  
3. Click a request to see details, then check the **Cookies** tab to see what was sent.  

