## Open Redirect on HackerOne Events

## Description
**Affected URL:** `https://hackevents.pwnedbox.site/`

The application is vulnerable to an Open Redirect through the `/redirect` endpoint and its `url` parameter. The parameter accepts an external URL without proper validation, allowing users to be redirected from the trusted application domain to an external website.

## Steps to Reproduce
1. Open `https://hackevents.pwnedbox.site/`.
2. Navigate to the highlighted speaker profile link.
3. Intercept the redirect request using Burp Suite.
4. Identify the `url` parameter in the `/redirect` endpoint.
5. Replace its value with an external destination.
6. Visit the crafted URL and observe the redirection to Bing.

## POC (Proof of Concept)

**Lab Address:**
```text
https://hackevents.pwnedbox.site/
```

**HTTP Method:** GET

**Affected Endpoint:** `/redirect`

**Vulnerable Parameter:** `url`

**Payload:**
```text
https%3a%2f%2fbing%2ecom
```

**Crafted Request:**
```http
GET /redirect?url=https%3a%2f%2fbing%2ecom HTTP/2
Host: hackevents.pwnedbox.site
```

**Crafted URL:**
```text
https://hackevents.pwnedbox.site/redirect?url=https%3a%2f%2fbing%2ecom
```

**HTTP Response Evidence:**
```http
HTTP/2 302 Found
Location: https://bing.com
```

**Observed Result:**

The application responds with an HTTP `302 Found` status and sets the `Location` header to `https://bing.com`. When the crafted URL is opened, the browser navigates from the lab domain to Bing, confirming the Open Redirect vulnerability.

**Screenshot:**

<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/0d11ff90-4743-4727-b054-aea0e4789f0a" />

<img width="1732" height="908" alt="image" src="https://github.com/user-attachments/assets/564f9083-fa12-43e7-825d-6e4dac829b92" />

<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/d5c268ca-fe7e-4085-859e-7f3c434e2d75" />

<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/d978bf12-2a13-4273-954b-2a673e61d8ca" />

## Impact
1. **Phishing Attacks:** Attackers can use links containing the trusted application domain to redirect users to fraudulent websites.
2. **Credential Theft Risk:** Users could be redirected to fake login pages designed to collect their credentials.
3. **User Deception:** The trusted domain in the original link may make malicious destinations appear legitimate.
4. **Social Engineering:** The vulnerability could be used to make deceptive links more convincing in phishing campaigns.

## Remediation
1. **Strict URL Validation:** Validate the `url` parameter against a predefined allowlist of trusted destinations.
2. **Block Untrusted Domains:** Reject arbitrary external URLs that are not explicitly approved.
3. **Use Relative Paths:** Prefer predefined internal paths instead of accepting complete user-controlled redirect URLs.
4. **Validate Before Redirecting:** Decode and normalize the supplied URL before checking whether the destination is permitted.
5. **Implement Safe Fallbacks:** Redirect users to a predefined internal page when the supplied destination fails validation.
