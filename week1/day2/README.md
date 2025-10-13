# Day 2 - HTTP (requests/responses), Cookies, Status Codes

## Table of Contents

### HTTP (requests/responses)

1. [Introduction HTTP](#introduction-http)
2. [Components of HTTP-based system](#components-of-http-based-system)
3. [Basic Aspects of HTTP](#basic-aspects-of-http)
4. [What Can Be COntrolled by HTTP](#what-can-be-controlled-by-http)
5. [HTTP Flow](#http-flow)
6. [Links for resources](#links-for-resources)

### Burp

1. [Introduction Burp](#introduction-burp)
2. [Core Tools in Burp Suite](#core-tools-in-burp-suite)
3. [First Test( First Lab)](#first-test-first-lab-)

### Cookies

1. [DOM-Based Cookie Manipulation](#dom-based-cookie-manipulation)
2. [Impact](#impact)

### Status Codes (1xx, 2xx, ... 5xx)

---

## Overview of HTTP
**HTTP (HyperText Transfer Protocol)** is a protocol udes to fetch resources as HTML documents, images, videos and scripts.
It`s the foundation of data exchange on the Web and follows a **client-server model**.

## Introduction HTTP

- **Layer:** Aplication layer protocol
- **Transport:** Usually TCP or TLS-encrypted TCP
- **Type:** Requet-response protocol
- **Story:** Crated in the earle 1990s.
- **Purpose:** Retrieve and send web resources.

---

## Components of HTTP-based system

### CLient (User-Agent)

- Initial requests.
- Fetches HTML documents and additional resources.
- Ganerate new HTTP request.
- Enables naigation through hyperlinks by translating user actions.

### Web Server 

- Handles client requests and returns responses.
- Can generate resouces dynamically using databases or other backend systems.

---

### Proxies 

- Internadiate entities between clients and servers.
- Can be **transparent** (unchanged) or **non-transparent** (modify).
- Comon proxy functions include:
	- **Caching** (public or private)
	- **Filtering** (anticirus, parental control)
	- **Load balancing**
	- **Authentication**
	- **Logging**

## Basic Aspects of HTTP

| Property | Description |
|----------|-------------|
| **Simlicity** | Humaan-readable messeges in HTTP/1.1 make it easy to debug. |
| **Extensibility** | Custom headers can introduce new function. |
| **Statelessness** | Each request is independent - the protocol itself keeps np seesion state. |
| **Session Support** | Session can be maintained using **cookies**. |
| **Connection Handling** | Built on TCP. |

---

## What Can Be Controlled by HTTP

1. **Caching** - Control  how and for how long resouces are cached by clients and proxies.
2. **Relaxing the Origin constains** - Allow resources sharing betweend domains.
3. **Authentication** - Restrict access using headers (WWW-Autenticate) or cookies.
4. **Proxy and Tunneling** - Route requests throught intermadiares (HTTP proxies, SOCKS).
5. **Sessions** - Maintain stateful user session using cookies.

---

## HTTP Flow

1. **Open a TCP connection**
	- The client opens or reuses a TCP connection to the server.
2. **Send an HTTP Request**

	```http
	GET / HTTP/1.1
	Host: hostname.org
	Accept-Language: en

---

## Links for Resources

1. [MDN - Overview of HTTP (requests & responses)](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Overview)


## Overview of Burp

---

## Introdution Burp

**Burp Suite** is a powerful toolkit for web application security testing, developed by PortSwingger. It`s widely used by ethical hackers, penetration tester, and bug bounty hunters.

---

## Core Tools in Burp Suite

| Tools | Description |
|-------|-------------|
| **Proxy** | Itercepts and modifies HTTP/S traffic between browser and server. |
| **Spider** | Crawls websites to discover endpoints and map the application. |
| **Intruder** | Sends payloads to test for weaknesses. |
| **Decoder** | Encoder/decodes date (e.g. Base64, URL encoding). |

---

## First Test ( First Lab )

Below i descibe all the stages of my work and learning process with Burp Suite

---

### Getting Started

1. I reqistered on the [PortSwigger](https://portswigger.com) website.
2. After studing the documentation, i began my first practical lab.
	- (Link to the lab and my profile will be added in the "Links" section below)
3. Once i understood the interface and how Burp Suite works, I proceeded with the lab assignment.

---

### Lab Execution Steps

1. Logged into my account using a test browser and opened the lab link.
2. Launched the lab.
3. After meeting the lab requirements, I logged into the fake website and received $100 for shopping.
4. Selected the most expensive item priced over $1,000.
5. Used Burp Suite to inspect the POST responses.
6. Foud that the item price was passed in the request and changed it to $0.01.
7. Forwarded the modified request using Forward.
8. Stopped Burp interception.
9. Refreshed the page and confirmed the item was added to the cart for one cent.
10. Lab seccessfully completed!

---

### Summary

Thanks to this first lab, I learned:
- How to work with Burp Suite labs.
- Basic mechanics of Burp Suite.
- How to inspect and manipulate HTTP requests.
- The foundation of web application security testing.

---

### Links

- [PortSwigger Labs](https://portswigger.net/web-security/logic-flaws/examples/lab-logic-flaws-excessive-trust-in-client-side-controls)
- [PortSwigger Profile](https://portswigger.net/web-security/dashboard) 

---

## Cookies

### DOM-Bades Cookie Manipulation 

**Definition** Occurs when attacker-controlled data is written into cookies via JavaScript, turnin normally safe data into a security risk.

### Example:

	```Javascript
	document.cookie = 'cookieName=' + location.hash.slice(1);

- This allows attackers to set arbitary cookie values via crafted URLs.

---

### Impact 

- Can alter website behavior (e.g., swithing modes).
- Enables session fixation attacks by setting known session tokens.
- May affect other sites under the same domain.

---

### Link for documentation

- [PortSwigger Cookie-Manipilation](https://portswigger.net/web-security/daom-based/cookie-manipulation)

