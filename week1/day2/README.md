# Day 2 - HTTP (requests/responses), Cookies, Status Codes


## Overview of HTTP
**HTTP (HyperText Transfer Protocol)** is a protocol used to fetch resources as HTML documents, images, videos, and scripts.
It`s the foundation of data exchange on the Web and follows a **client-server model**.

## Table of Contents
1. [Introduction](#introduction)
2. [Components of HTTP-based system](#components-of-http-based-system)
3. [Basic Aspects of HTTP](#basic-aspects-of-http)
4. [What Can Be COntrolled by HTTP](#what-can-be-controlled-by-http)
5. [HTTP Flow](#http-flow)

---

## Introduction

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

