# Task 1

## What is DNS?
DNS (Domain Name System) provides a simple way for people to communicate with devices on the internet **without remembering complex numerical addresses**.

Just like every house has a **unique address** to receive mail, every device connected to the internet has a **unique IP address** used for communication.

## IP Address
An **IP address** is a numerical label assigned to every device on a network.

Example:
104.26.10.229

An IPv4 address consists of:
- **4 sets of numbers**
- Each number ranges from **0–255**
- Numbers are separated by **periods (.)**
=============================================================================================
# Task 2

# Domain Hierarchy

The Domain Name System (DNS) uses a hierarchical structure.  
At the top is the **Root Domain**, followed by **Top-Level Domains (TLDs)**, **Second-Level Domains**, and **Subdomains**.

Example hierarchy:

Root Domain (.)
│
├── Top-Level Domain (TLD)
│   ├── .com
│   ├── .org
│   ├── .edu
│   └── .bd
│
├── Second-Level Domain
│   └── tryhackme
│
└── Subdomain
    └── admin.tryhackme.com

Types of TLD: two types

### gTLD (Generic Top-Level Domain)
Indicates the **purpose of the domain**.
Examples:
- `.com` – Commercial
- `.org` – Organization
- `.edu` – Education
- `.gov` – Government

### ccTLD (Country Code Top-Level Domain)
Represents **a specific country or region**.

Examples:
- `.bd` – Bangladesh
- `.ca` – Canada
- `.co.uk` – United Kingdom
- `.jp` – Japan

## Second-Level Domain (SLD)

The **Second-Level Domain** is the **name chosen when registering a domain**.

Example:
tryhackme.com

Rules:
- Maximum **63 characters**
- Allowed characters:
  - `a-z`
  - `0-9`
  - `- hyphen`

## Subdomain

A **subdomain** appears **to the left of the Second-Level Domain**.

Example:
admin.tryhackme.com

- `admin` → Subdomain
- `tryhackme` → Second-Level Domain
- `.com` → TLD

Example with multiple subdomains:
jupiter.servers.tryhackme.com

Maximum total domain length: **253 characters**.
======================================================================================

# Type 3

# DNS Record Types

DNS is not only used for websites. It also stores different types of records that provide various kinds of information about a domain.

---
## A Record

An **A (Address) Record** maps a **domain name to an IPv4 address**.

Example:
104.26.10.229

Example usage:
tryhackme.com → 104.26.10.229

## AAAA Record

An **AAAA Record** maps a **domain name to an IPv6 address**.

Example:
2606:4700:20::681a:be5

Example usage:
tryhackme.com → 2606:4700:20::681a:be5

## CNAME Record

A **CNAME (Canonical Name) Record** maps a **domain or subdomain to another domain name**.

Example:

store.tryhackme.com → shops.shopify.com

Then DNS performs another lookup to find the **IP address of shops.shopify.com**.

## MX Record

An **MX (Mail Exchange) Record** specifies the **mail servers responsible for receiving emails for a domain**.

Example:
alt1.aspmx.l.google.com

MX records include a **priority value**, which tells email systems **which mail server to try first**.

Example:
- Primary mail server
- Backup mail server if the first fails
 
      ## How it Works

        Suppose someone sends an email to: you@tryhackme.com
        1. The sender’s mail server looks up the **MX record** for `tryhackme.com`.  
            MX records usually list **multiple mail servers with priorities**:

| Priority | Mail Server                        |
|----------|-----------------------------------|
| 10       | alt1.aspmx.l.google.com (primary) |
| 20       | alt2.aspmx.l.google.com (backup)  |

3. Email is first sent to the **primary server (priority 10)**.  
4. If the primary is **unreachable**, the email is sent to the **backup server (priority 20)**.  
5. The server then delivers the email to the recipient’s mailbox.

# Why MX Record (Mail Exchange)

- MX records specify **which mail servers handle emails** for a domain.  
- They include **priority**, so email tries the **primary server first**, then backups if needed.  
- Necessary for **reliable email delivery**.  
- Not used for websites — only for **email**.  

**Analogy:** MX = the **post office for your domain’s email**.

---
# TXT Record (Text Record)

A **TXT record** stores **text information** for a domain.  
It is mainly used for **email security** and **domain verification**, not for websites.

## Common Uses
- **Email verification** (SPF) → which servers can send email for the domain  
- **DMARC policies** → how to handle fake/spam emails  
- **Domain ownership verification** → prove you own the domain  

## Examples

@ TXT "v=spf1 include:_spf.google.com ~all" # SPF record for email
_dmarc.example.com TXT "v=DMARC1; p=reject" # DMARC policy
_acme-challenge.example.com TXT "token_value_here" # Domain verification
@ TXT "MS=ms12345678" # Microsoft verification
====================================================================================================

# Task 4

# How a DNS Request Works

When you request a domain (like `www.tryhackme.com`), DNS works in a step-by-step process:

---

## 1. Local Cache Check
- Your computer first checks its **local DNS cache**.  
- If the address was looked up recently, it returns the IP immediately.  
- This is common for popular websites (Google, Facebook, Twitter).

---
## 2. Recursive DNS Server
- If not found locally, your computer asks a **Recursive DNS Server** (usually provided by your ISP).  
- The recursive server also has a **cache** of recently requested domains.  
- If it finds a result, it returns it to your computer, and the request ends.

---

## 3. Root DNS Servers
- If the recursive server doesn’t know, it asks the **root DNS servers**.  
- Root servers act as the **backbone of DNS** and redirect the request to the correct **TLD server** (based on `.com`, `.org`, `.bd`, etc.).

---

## 4. Top-Level Domain (TLD) Server
- The **TLD server** knows which **authoritative server** holds the DNS records for the requested domain.  
- Example: `.com` TLD server directs requests for `tryhackme.com` to its authoritative servers.

---

## 5. Authoritative DNS Server
- The **authoritative server** stores the DNS records for the domain.  
- Example nameservers for `tryhackme.com`:
  - `kip.ns.cloudflare.com`
  - `uma.ns.cloudflare.com`
- Returns the **IP address or requested DNS record** to the recursive server.

---

## 6. Response & Caching
- The recursive server caches the response for future requests.  
- TTL (**Time To Live**) indicates **how long** the record should be cached (in seconds).  
- Finally, the IP or DNS record is returned to your computer, completing the request.

---

## ASCII Flow Diagram

```text
Your Computer
      │
      ▼
Local Cache? ──► Yes: Return IP
      │ No
      ▼
Recursive DNS Server (ISP or chosen)
      │
      ▼
Root DNS Server
      │
      ▼
TLD Server (.com, .org, etc.)
      │
      ▼
Authoritative DNS Server (e.g., kip.ns.cloudflare.com)
      │
      ▼
Recursive DNS caches result
      │
      ▼
Your Computer receives IP