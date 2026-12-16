# Burp Suite Repeater

## 1. Introduction

Burp Suite Repeater is a tool used to manually modify and resend HTTP requests to a server.

It helps security testers investigate how an application responds to different inputs and request configurations.

## 2. Purpose of Repeater

Repeater is useful for:
- Modifying HTTP requests.
- Resending requests multiple times.
- Testing different parameter values.
- Analyzing server responses.
- Investigating application behavior.

## 3. How Repeater Works

```text
Intercept HTTP Request
          |
          v
     Send to Repeater
          |
          v
    Modify the Request
          |
          v
      Send Request
          |
          v
   Analyze the Response
```

## 4. How to Use Repeater

1. Open Burp Suite.
2. Navigate to Proxy → HTTP History.
3. Select a request from an authorized practice application.
4. Right-click the request.
5. Select Send to Repeater.
6. Open the Repeater tab.
7. Examine the request.
8. Modify a harmless parameter.
9. Click Send.
10. Analyze the server response.

## 5. Example

Original request:

```http
GET /products?id=10 HTTP/1.1
Host: example.com
```

Modified request:

```http
GET /products?id=20 HTTP/1.1
Host: example.com
```

The purpose is to observe how the application responds to different parameter values.

This example is illustrative and does not demonstrate an actual vulnerability.

## 6. What to Analyze

When examining the response, look at:

- HTTP status code.
- Response headers.
- Response body.
- Changes in returned data.
- Error messages.
- Response time.

## 7. Importance in Penetration Testing

Repeater is especially useful when testing:
- Input validation.
- Authentication behavior.
- Access control.
- SQL injection in authorized labs.
- API parameters.
- Business logic.

## 8. Key Learnings

- Understood the purpose of Repeater.
- Learned how to send requests from Proxy to Repeater.
- Practised modifying HTTP parameters.
- Learned how to analyze server responses.

