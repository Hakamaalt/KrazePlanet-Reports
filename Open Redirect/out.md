## Open Redirect - Semrush

## Description
The application at `https://out.pwnedbox.site/` is vulnerable to an Open Redirect through the `url` parameter in `index.php`. The parameter accepts externally supplied URLs, allowing an attacker to specify an arbitrary destination. The server responds with an HTTP 302 redirect, causing the browser to navigate to the supplied external website.

**Affected URL:** https://out.pwnedbox.site/  
**HTTP Method:** GET  
**Affected Parameter:** `url`

## Steps to Reproduce
1. Open `https://out.pwnedbox.site/index.php?tab=keywords`.
2. Click the **Visit Page** button for any keyword entry.
3. Intercept the outgoing request using Burp Suite and send it to Intruder.
4. Modify the `url` parameter to specify an external destination:

   ```text
   https://google.com
   ```

5. Send the request and inspect the server response.
6. Observe the HTTP 302 response containing the supplied external destination in the `Location` header.
7. Open the crafted URL in a browser and verify that it redirects to Google.

## POC (Proof of Concept)
**Lab Address:** https://out.pwnedbox.site/

**HTTP Method:** GET

**Vulnerable Parameter:** `url`

**Payload:**
```text
https://google.com
```

**Crafted URL:**
```text
https://out.pwnedbox.site/index.php?url=https%3A%2F%2Fgoogle.com
```

**Request:**
```http
GET /index.php?url=https%3A%2F%2Fgoogle.com HTTP/2
Host: out.pwnedbox.site
```

**Observed Response:**
```http
HTTP/2 302 Found
Location: https://google.com
```

**Observed Result:**

The server accepts the externally supplied URL and responds with an HTTP 302 redirect. The `Location` header contains the specified Google destination. When the crafted URL is opened in a browser, the user is redirected from `out.pwnedbox.site` to Google, confirming the Open Redirect vulnerability.

**Screenshot:**

<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/35fc8579-66ef-455c-a70a-d4d463bad53c" />

<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/5f426313-a396-4209-9e72-843cb497275a" />

<img width="1918" height="960" alt="image" src="https://github.com/user-attachments/assets/e73fb338-237e-49d7-b81c-a72e25aa3f70" />

<img width="1835" height="984" alt="image" src="https://github.com/user-attachments/assets/f04bd429-07f4-4a08-8c53-64a1b0facc56" />

<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/1f46ec9b-d2c0-4f3a-ad84-8c2f5fcf90e8" />

## Impact
An attacker could exploit this vulnerability to create links that appear to originate from the trusted application domain but redirect users to attacker-controlled websites.

Potential consequences include:
- Redirecting users to phishing websites designed to steal credentials.
- Facilitating social engineering attacks through deceptive links.
- Abusing the application's domain reputation to make malicious links appear trustworthy.
- Potential exposure of users to malicious external content.

## Remediation
1. Validate redirect destinations against a strict allowlist of trusted domains.
2. Reject arbitrary external URLs supplied through the `url` parameter.
3. Prefer predefined internal paths or relative URLs instead of accepting user-controlled redirect destinations.
4. Normalize and validate URLs before processing redirects.
5. Use a safe default destination whenever redirect validation fails.
