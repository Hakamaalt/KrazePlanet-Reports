## Open redirect filter bypass

## Description
**Affected URL:** `https://zaption.pwnedbox.site/logout`

The logout endpoint accepts a user-controlled `returnTo` parameter without properly restricting external redirect destinations. By using a crafted URL containing additional slashes, the redirect filter can be bypassed, allowing redirection to an external website.

## Steps to Reproduce
1. Open `https://zaption.pwnedbox.site/` and log in to the application.
2. Intercept the logout request using Burp Suite.
3. Send the request to Burp Suite Intruder and test different URL variations in the `returnTo` parameter.
4. Use the crafted redirect value `https://bing.com////`.
5. Observe the HTTP 302 response containing the external redirect destination.
6. Open the resulting URL in a browser and verify that it redirects to Bing.

## POC (Proof of Concept)

**Lab Address:**
```text
https://zaption.pwnedbox.site/
```

**HTTP Method:** GET

**Vulnerable Parameter:** `returnTo`

**Payload:**
```text
https://bing.com////
```

**Crafted Request:**
```http
GET /logout?returnTo=/https%3a%2f%2fbing%2ecom%2f%2f%2f HTTP/2
Host: zaption.pwnedbox.site
```

**Observed Result:**

The server responds with HTTP `302 Found` and includes the crafted external destination in the `Location` header. When the resulting URL is opened in a browser, the user is redirected to Bing, confirming that the redirect filter can be bypassed.

**Screenshot:**

<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/1006d581-8667-47b4-8db6-e7ed38c085d7" />

<img width="1724" height="912" alt="image" src="https://github.com/user-attachments/assets/e12b5f21-f084-49db-a056-123bb2c2f358" />

<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/26871b8c-2242-46f3-996d-32bce84b4778" />

<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/8233f3dd-3e8a-4d37-b4b8-df94b2f104d1" />


## Impact
1. **Phishing Attacks:** Attackers can create deceptive links using the trusted application domain to redirect users to fraudulent websites.
2. **User Deception:** Users may trust the original application URL and overlook the external destination.
3. **Malicious Website Redirection:** Attackers could redirect users to websites hosting malicious or deceptive content.
4. **Credential Theft Risk:** The redirect could be abused to direct users to fake login pages designed to collect credentials.

## Remediation
1. **Strict URL Validation:** Validate the `returnTo` parameter before processing any redirect.
2. **Domain Allowlisting:** Permit redirects only to predefined internal paths or explicitly approved domains.
3. **URL Normalization:** Normalize and decode redirect values before validation to prevent encoded-slash and slash-based bypass techniques.
4. **Reject External Destinations:** Block arbitrary external URLs and malformed redirect values.
5. **Safe Fallback:** Redirect users to a predefined internal page whenever the supplied destination fails validation.
