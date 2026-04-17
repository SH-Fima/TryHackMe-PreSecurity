# Task 1
## How Websites Work

When you visit a website:

1. Your browser (like Safari or Google Chrome) makes a **request** to a web server asking for information about the page you're visiting.
2. The web server responds with **data** that your browser uses to display the page.
3. **Web server:** A dedicated computer somewhere in the world that handles your requests.

> Essentially: **Your browser asks → The server responds → Your browser shows the page.**

---

## Major Components of a Website

### 1. Front End (Client-Side)
- What your browser renders.
- Includes everything you see and interact with: text, images, buttons, forms, etc.
- Built using languages like **HTML, CSS, and JavaScript**.

### 2. Back End (Server-Side)
- Processes your requests and sends back responses.
- Handles things like databases, user authentication, and server logic.
- Built with languages and frameworks like **Python (Django/Flask), JavaScript (Node.js), PHP, Ruby on Rails**, etc.

---
===================================================================================
# Task 3

## HTML (HyperText Markup Language)

HTML is the language websites are written in.  
**Elements (or tags)** are the building blocks of HTML pages and tell the browser how to display content.
### Basic HTML Structure


<!DOCTYPE html>
<html>
  <head>
    <title>My First Website</title>
  </head>
  <body>
    <h1>Welcome to My Website</h1>
    <p>This is a paragraph.</p>
  </body>
</html>

===========================================================================

# Task 3
# JavaScript (JS) Basics

JavaScript is one of the most popular coding languages in the world and allows web pages to become **interactive**.  

- **HTML:** Creates the structure and content of a website.  
- **JavaScript:** Controls the **functionality** of web pages.  
- Without JavaScript, pages are static and cannot respond to user actions.

---

## What JavaScript Can Do

- Dynamically update page content in real-time
- Add interactivity (e.g., buttons, forms, menus)
- Change styles when events occur (like hover or click)
- Animate elements or create moving effects

> Example: Changing a button’s style or text when a user clicks it.

---

## Adding JavaScript to a Page

JavaScript can be added in two ways:

 **Inline within `<script>` tags**:

<script>
  console.log("Hello, World!");
</script>

<script src="/location/of/javascript_file.js"></script>

==============================================================================
# Task 4
# Sensitive Data Exposure

Sensitive Data Exposure occurs when a website **does not properly protect sensitive information** and it becomes visible to the end-user.  
This often happens in the **frontend source code** (HTML or JavaScript).

---

## How It Happens

- Websites are built using many **HTML elements (tags)**, all of which are viewable by right-click → **View Page Source**.
- Developers may forget to remove:
  - Login credentials (usernames/passwords)
  - Hidden links to private pages
  - API keys or tokens
  - Other sensitive data in HTML comments or JS code

> Example:  
> An HTML comment contains temporary login credentials:
>
> ```html
> <!-- Temporary login: admin / Pass1234 -->
> ```

If an attacker finds this, they could:
- Log in to restricted areas of the website
- Access backend components
- Escalate their privileges within the application

---

## Security Assessment Tip

Whenever reviewing a web application for security issues:

1. **View the page source code** to inspect HTML and JavaScript.
2. Look for:
   - Exposed login credentials
   - Hidden links or pages
   - API keys or secrets in comments or scripts
3. Report or fix any sensitive data exposure immediately.

---

### Key Takeaway

Even a small oversight in frontend code can **expose sensitive data**, giving attackers an opportunity to compromise the application.  
Always sanitize and remove sensitive information before deployment.

================================================================================
# Task 5
# HTML Injection

**HTML Injection** is a vulnerability that occurs when a website displays **unfiltered user input** on a page.

If a website fails to **sanitize user input** (remove or filter malicious content), an attacker can insert their own **HTML code** into the page.

---

## Why Input Sanitization is Important

User input is often reused in different parts of a website:

- Displayed on the page (frontend)
- Used in server logic
- Sent to databases

If this input is not properly filtered, attackers may inject malicious code.

> A related vulnerability is **Database Injection**, where attackers manipulate database queries.  
> However, **HTML Injection happens on the client-side (browser)**.

---

## How HTML Injection Works

When a website displays user input directly on the page, attackers can submit **HTML or JavaScript code**.

The browser will interpret this code and execute it as part of the page.

Example scenario:

A form asks:


What's your name?
_____________________
|____________________|

    Say Hello

The input is passed into a JavaScript function like this:

`javascript
function sayHi(name){
  document.getElementById("output").innerHTML = "Hello " + name;
}


# Security Rule: User Input

**Never trust user input.**  

Developers should always **sanitize user input** before using it in their application.

---

## Possible Protections

1. **Remove HTML tags** from input  
   ```html
   <!-- Remove any <h1>, <script>, <div> tags etc. -->