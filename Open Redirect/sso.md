## Open Redirect - Tumblr

## Description
**Affected URL:** `https://sso.pwnedbox.site/`

The application's logout functionality is vulnerable to an Open Redirect through the `redirect_to` parameter. By manipulating this parameter with a crafted URL containing a backslash and an external hostname, an attacker can cause users to be redirected to an unintended external destination.

## Steps to Reproduce
1. Open `https://sso.pwnedbox.site/` and log in to the application.
2. Click the **Log out** button while Burp Suite Proxy is intercepting requests.
3. Capture the logout request and locate the `redirect_to` parameter.
4. Replace its value with the following payload:
   `https://bing.com\@www.tumblr.com/dashboard`
5. Forward the modified request.
6. Observe that the browser redirects to Bing.

## POC (Proof of Concept)

**Lab Address:**
```text id="x8k2ma"
https://sso.pwnedbox.site/
```

**HTTP Method:** GET

**Vulnerable Parameter:** `redirect_to`

**Payload:**
```text id="v4n9qb"
https://bing.com\@www.tumblr.com/dashboard
```

**Crafted Request:**
```http id="m2p7yc"
GET /?action=logout&redirect_to=https://bing.com\@www.tumblr.com/dashboard HTTP/1.1
Host: sso.pwnedbox.site
```

**Observed Result:**

The application accepts the modified `redirect_to` value during logout and redirects the browser to Bing instead of the expected destination. This confirms that the logout functionality allows redirection to an external website.

**Screenshot:**

<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/17879f14-79d1-45b6-907d-770fb7076a48" />

<img width="1919" height="1027" alt="image" src="https://github.com/user-attachments/assets/7b32c449-ee9e-455f-b754-70b68665571e" />

<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/22ecbeec-b844-47ce-816e-17ac51aa096c" />

<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/5f5e34c4-8012-4bc8-9d1c-746b0cdc3694" />

## Impact
1. **Phishing Attacks:** Attackers can create deceptive logout links that redirect users to fraudulent websites.
2. **User Deception:** The trusted application domain in the initial URL may make the redirect appear legitimate.
3. **Credential Theft Risk:** Users could be redirected to fake login pages designed to capture their credentials.
4. **Social Engineering:** The behavior can be exploited to make malicious links more convincing in phishing campaigns.

## Remediation
1. **Strict URL Validation:** Validate the `redirect_to` parameter against an allowlist of approved destinations.
2. **Reject External Domains:** Block arbitrary external URLs that are not explicitly trusted.
3. **Normalize URL Inputs:** Parse and canonicalize URLs before validation, including handling backslashes and special characters consistently.
4. **Use Internal Redirect Paths:** Prefer predefined internal destinations instead of accepting complete user-controlled URLs.
5. **Implement Safe Fallbacks:** Redirect users to a default internal page when the supplied destination fails validation.
