# Burp Suite Decoder

## 1. Introduction

Burp Suite Decoder is a tool used to encode, decode and transform data into different formats.

It helps testers understand how data is represented and transmitted in web applications.

## 2. Purpose of Decoder

Decoder is useful for:
- Encoding data.
- Decoding encoded strings.
- Identifying different data formats.
- Transforming data for analysis.
- Understanding encoded parameters and values.

## 3. Common Encoding Formats

### URL Encoding

URL encoding converts characters into a format suitable for URLs.

Example:

Original:

```text
hello world
```

URL encoded:

```text
hello%20world
```

### Base64 Encoding

Base64 represents binary data using a set of printable characters.

Example:

Original:

```text
hello
```

Base64:

```text
aGVsbG8=
```

### HTML Encoding

HTML encoding represents special characters using HTML entities.

Example:

```text
< becomes &lt;
> becomes &gt;
```

### Hexadecimal

Hexadecimal represents values using digits 0–9 and letters A–F.

Example:

```text
hello
```

Hexadecimal representation:

```text
68656c6c6f
```

## 4. How to Use Decoder

1. Open Burp Suite.
2. Navigate to Decoder.
3. Enter a sample string.
4. Select an encoding or decoding operation.
5. Observe the transformed output.
6. Compare the original and transformed values.

## 5. Practical Example

Input:

```text
aGVsbG8=
```

Operation:

Base64 Decode

Output:

```text
hello
```

## 6. Importance in Security Testing

Decoder helps security testers analyze encoded data found in:
- HTTP parameters.
- Cookies.
- Request bodies.
- API communication.
- Application-generated values.

Encoding is not encryption. Base64 and URL encoding do not provide confidentiality.

## 7. Key Learnings

- Understood encoding and decoding.
- Practised URL encoding.
- Practised Base64 encoding and decoding.
- Learned hexadecimal representation.
- Understood the role of Decoder in web security testing.

