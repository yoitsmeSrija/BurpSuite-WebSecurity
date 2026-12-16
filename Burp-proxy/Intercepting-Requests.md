# Intercepting HTTP Requests Using Burp Suite

## 1. Objective

To understand how HTTP requests can be intercepted and inspected using Burp Suite Proxy.

## 2. Tools Used

- Burp Suite Community Edition
- Kali Linux
- Firefox Browser
- Authorized practice website

## 3. Procedure

### Step 1: Open Burp Suite

Launch Burp Suite in Kali Linux.

### Step 2: Configure Browser Proxy

Configure Firefox to route traffic through Burp Suite.

Common local proxy settings:

- HTTP Proxy: 127.0.0.1
- Port: 8080

### Step 3: Open Proxy

Navigate to:

Proxy → Intercept

Ensure interception is enabled.

### Step 4: Visit a Website

Open an authorized practice website in Firefox.

### Step 5: Intercept the Request

Burp Suite pauses the outgoing request and displays its contents.

### Step 6: Analyze the Request

Examine:
- HTTP method
- Requested path
- Host
- Headers
- Parameters
- Cookies, if present

### Step 7: Forward the Request

Use Forward to allow the request to continue to the server.

Use Drop only when you intentionally want to discard the request.

## 4. Observations

During interception, the request can be examined before reaching the server.

This helps understand how browsers communicate with web applications.

## 5. Security Applications

Request interception is useful for:
- Analyzing authentication requests.
- Inspecting user-submitted data.
- Understanding session handling.
- Investigating application behavior.
- Preparing requests for further testing.

## 6. Screenshots

Add your own screenshots:

- Burp Suite Proxy interface.
- Intercepted HTTP request.
- Request headers and parameters.

## 7. Conclusion

This exercise helped me understand how Burp Suite Proxy intercepts HTTP traffic and allows security testers to inspect browser-server communication.

