# HTTP History in Burp Suite

## 1. Introduction

HTTP History is a feature available under Burp Suite Proxy that records HTTP requests and responses passing through the proxy.

It allows testers to review previously captured traffic without needing to intercept each request again.

## 2. Purpose of HTTP History

HTTP History helps testers:
- View previously captured requests.
- Examine server responses.
- Identify application endpoints.
- Understand request methods.
- Review headers and parameters.
- Analyze application behavior.

## 3. How to Access HTTP History

1. Open Burp Suite.
2. Navigate to Proxy.
3. Select HTTP History.
4. Browse an authorized practice website.
5. Observe the captured requests.

## 4. Information Available

HTTP History can display information such as:

| Information | Description |
|---|---|
| Host | Target server |
| Method | GET, POST, etc. |
| URL | Requested resource |
| Status Code | Server response status |
| Length | Response size |
| MIME Type | Type of returned content |
| Request | Full HTTP request |
| Response | Full HTTP response |

## 5. Practical Analysis

While browsing a practice application:

1. Identify a GET request.
2. Examine its URL and headers.
3. Identify a POST request if the application has a form.
4. Examine its request body.
5. Review the corresponding server response.
6. Compare the behavior of different endpoints.

## 6. Importance in Security Testing

HTTP History helps testers understand the application's structure and identify requests that may require further investigation.

It is especially useful during reconnaissance and application mapping.

## 7. Key Learnings

- Learned how HTTP History records traffic.
- Understood how to review requests and responses.
- Learned how to identify endpoints and HTTP methods.
- Understood the importance of traffic analysis.

