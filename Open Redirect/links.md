## Open Redirect - Omise

## Description
The application at `https://links.pwnedbox.site/` is vulnerable to an Open Redirect caused by URL path manipulation. By supplying multiple forward slashes followed by an external hostname, an attacker can cause the server to return an HTTP 302 redirect to an external destination.

This behavior allows attackers to abuse the trusted `links.pwnedbox.site` domain to redirect users to potentially malicious or phishing websites.

**Affected URL:** https://links.pwnedbox.site/  
**HTTP Method:** GET  
**Affected Endpoint:** `/`

## Steps to Reproduce
1. Open the Omise Developer Blog at `https://links.pwnedbox.site/`.
2. Intercept the HTTP request using Burp Suite.
3. Send the request to Burp Suite Repeater.
4. Modify the request path by inserting multiple forward slashes followed by an external destination:

   ```text
   ///google.com
   ```

5. Send the modified request and inspect the server response.
6. Observe the HTTP 302 response and its `Location` header.
7. Open the following crafted URL in a browser and verify that it redirects to Google:

   ```text
   https://links.pwnedbox.site///google.com
   ```

## POC (Proof of Concept)
**Lab Address:** https://links.pwnedbox.site/

**HTTP Method:** GET

**Affected Endpoint:** `/`

**Payload:**
```text
///google.com
```

**Crafted URL:**
```text
https://links.pwnedbox.site///google.com
```

**Request:**
```http
GET ///google.com HTTP/2
Host: links.pwnedbox.site
```

**Observed Result:**

The server responds with an `HTTP/2 302 Found` status and a `Location` header containing the manipulated redirect path:

```http
HTTP/2 302 Found
Location: ///google.com
```

When the crafted URL is opened in a browser, the browser navigates away from `links.pwnedbox.site` to the external Google website. This confirms that the application can be abused to redirect users to an external destination through URL path manipulation.

**Screenshot:**

<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/ab7fe898-1780-44b8-9e06-5b1677cd527c" />

<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/5d4bb35b-0a31-4e55-9bc1-31a694f68ffa" />

<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/87719e0c-a935-4d01-a3d1-65efefc0db26" />

## Impact
An attacker could exploit this behavior to distribute crafted links that initially appear to belong to the trusted `links.pwnedbox.site` domain.

Potential consequences include:
- Redirecting users to phishing websites designed to steal credentials.
- Abusing the trusted domain's reputation to make malicious links appear legitimate.
- Facilitating social engineering attacks through deceptive redirects.
- Potential exposure of users to malicious external content.

## Remediation
1. Validate redirect destinations against a strict allowlist of trusted domains.
2. Reject external destinations and suspicious URL paths containing manipulated slash sequences.
3. Use predefined internal paths instead of accepting arbitrary redirect destinations.
4. Normalize and validate URLs before processing redirects.
5. Use a safe default destination whenever redirect validation fails.
