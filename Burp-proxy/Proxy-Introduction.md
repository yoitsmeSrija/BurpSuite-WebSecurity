# Burp Suite Proxy

## 1. Introduction

Burp Suite Proxy is one of the primary tools used in web application security testing.

It acts as an intermediary between a web browser and a web server, allowing testers to inspect and modify HTTP and HTTPS traffic.

## 2. Purpose of Proxy

Proxy helps security testers:
- Intercept browser requests.
- Examine HTTP headers.
- Inspect request parameters.
- Analyze server responses.
- Understand communication between clients and servers.

## 3. How Proxy Works

The communication flow:

```text
Web Browser
     |
     v
Burp Suite Proxy
     |
     v
Web Server
     |
     v
Burp Suite Proxy
     |
     v
Web Browser
```

Burp Suite sits between the browser and the server, allowing traffic inspection.

## 4. Important Proxy Features

### Intercept
Allows testers to pause requests and responses before they continue.

### HTTP History
Stores captured HTTP requests and responses for later analysis.

### WebSockets History
Displays WebSocket communication captured through Burp.

### Proxy Settings
Allows configuration of proxy listeners, interception rules and other options.

## 5. Proxy Listener

A proxy listener is the local endpoint that receives browser traffic.

A common default configuration is:

- Interface: 127.0.0.1
- Port: 8080

The actual listener configuration should be checked inside Burp Suite.

## 6. Importance in Penetration Testing

Proxy is useful for understanding how an application handles:
- Login requests.
- Form submissions.
- Cookies.
- Session identifiers.
- API requests.
- User input.

## 7. Key Learnings

- Understood the role of Burp Proxy.
- Learned how browser traffic passes through Burp.
- Understood interception and HTTP History.
- Learned the purpose of proxy listeners.

