# Burp Suite Inspector

## 1. Introduction

Burp Suite Inspector is a feature that helps security testers examine and modify individual components of HTTP requests and responses.

It provides a structured view of information such as headers, parameters and cookies.

## 2. Purpose of Inspector

Inspector helps testers:
- Examine HTTP request components.
- View URL parameters.
- Inspect body parameters.
- Examine cookies.
- Review headers.
- Understand how data is structured.

## 3. Important Components

### Request Attributes

Displays information about the HTTP request.

### Request Headers

Contains additional information sent by the client.

Examples:
- Host
- User-Agent
- Accept
- Content-Type

### Request Parameters

Displays parameters included in the request.

Common types include:
- URL parameters.
- Body parameters.
- Other supported parameter types.

### Cookies

Displays cookies associated with the request.

Cookies are commonly used for session management.

### Response Attributes

Provides information about the server response.

### Response Headers

Displays headers returned by the server.

## 4. How to Use Inspector

1. Open Burp Suite.
2. Navigate to Proxy → HTTP History.
3. Select a request.
4. Open the Inspector panel.
5. Examine request headers.
6. Review available parameters.
7. Inspect cookies if present.
8. Examine response information where available.

## 5. Security Importance

Inspector is useful when investigating:
- Authentication information.
- Session cookies.
- Request parameters.
- Content types.
- Security-related HTTP headers.

For example, testers can examine whether session cookies include appropriate Secure, HttpOnly and SameSite attributes.

## 6. Key Learnings

- Understood the purpose of Inspector.
- Learned how to examine HTTP request components.
- Learned how to inspect parameters and cookies.
- Understood the importance of headers in web security testing.

