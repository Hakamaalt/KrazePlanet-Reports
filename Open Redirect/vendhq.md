## Open Redirect in the Path of Vend VDP

## Description
**Affected URL:** `https://vendhq.pwnedbox.site/`

The application is vulnerable to an Open Redirect due to improper URL path handling. By submitting a crafted path containing encoded backslashes followed by an external hostname, the application responds with an HTTP redirect to the external destination.

## Steps to Reproduce
1. Open `https://vendhq.pwnedbox.site/`.
2. Identify the URL path used for redirect testing.
3. Capture the request using Burp Suite and send it to Intruder.
4. Test different redirect payload variations, including the encoded backslash payload.
5. Submit the crafted path containing encoded backslashes followed by `bing.com`.
6. Open the resulting URL in a browser and verify the redirection to Bing.

## POC (Proof of Concept)

**Lab Address:**
```text
https://vendhq.pwnedbox.site/
```

**HTTP Method:** GET

**Affected Component:** URL Path

**Payload:**
```text
///%5c%5c%5c%5cbing%2ecom
```

**Crafted Request:**
```http
GET ///%5c%5c%5c%5cbing%2ecom HTTP/1.1
Host: vendhq.pwnedbox.site
```

**Observed Result:**

The server responds with an HTTP `302 Found` status and a `Location` header pointing to the crafted external destination. When the resulting URL is opened in a browser, the user is redirected to Bing, confirming the Open Redirect vulnerability.

**Screenshot:**

<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/a5100d89-c67d-4db5-b4d4-c4a59a9cfc69" />

<img width="1919" height="1040" alt="image" src="https://github.com/user-attachments/assets/e7ff7bf7-ed08-407c-aabc-62294620801f" />

<img width="1719" height="915" alt="image" src="https://github.com/user-attachments/assets/09c93647-c247-4835-8a8d-b2ad507ed36a" />

<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/1333e4d7-94a9-4acd-901d-5cf10ed2591d" />

<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/4528f87e-1ebd-4d41-b3da-8948d25824ce" />

## Impact
1. **Phishing Attacks:** Attackers can use the trusted application domain to redirect users to fraudulent websites.
2. **User Deception:** Users may trust the original domain and fail to recognize the external destination.
3. **Credential Theft Risk:** Users could be redirected to fake login pages designed to collect credentials.
4. **Malicious Content Distribution:** The redirect could be used to send users to websites hosting malicious or deceptive content.

## Remediation
1. **Normalize URL Paths:** Decode and normalize URL paths before processing redirect requests.
2. **Validate Redirect Destinations:** Allow redirects only to predefined and trusted internal destinations.
3. **Reject Encoded Backslashes:** Prevent encoded backslash variations from being interpreted as external redirect destinations.
4. **Block Untrusted Hostnames:** Reject arbitrary external hostnames supplied through URL paths.
5. **Use Safe Redirects:** Prefer predefined internal paths instead of constructing redirect destinations from user-controlled input.
