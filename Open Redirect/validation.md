## Open Redirect login account

## Description
**Affected URL:** `https://validation.pwnedbox.site/`

The application accepts a user-controlled redirect destination through the `redir` parameter. By supplying a crafted URL containing a nested redirect parameter and an encoded external destination, an attacker can cause users to be redirected outside the application.

## Steps to Reproduce
1. Open the validation lab.
2. Visit the following crafted URL:
   `https://validation.pwnedbox.site/?redir=llink?url=/%2f%2f%2f%2f%2fbing%2ecom`
3. Observe the Slack sign-in page displayed by the application.
4. Verify that the browser is subsequently redirected to Bing.

## POC (Proof of Concept)

**Lab Address:**
```text
https://validation.pwnedbox.site/
```

**HTTP Method:** GET

**Affected Parameter:** `redir`

**Payload:**
```text
llink?url=/%2f%2f%2f%2f%2fbing%2ecom
```

**Crafted URL:**
```text
https://validation.pwnedbox.site/?redir=llink?url=/%2f%2f%2f%2f%2fbing%2ecom
```

**Observed Result:**

The crafted URL displays the Slack sign-in page before the browser navigates to Bing. This demonstrates that the application allows the supplied redirect destination to lead users to an external website.

**Screenshot:**

<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/fdc7acc9-5169-46c9-a5bf-079530fff59b" />

<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/c75aa15a-30b0-4bfa-a33d-3357172a207e" />

## Impact
1. **Phishing Attacks:** Attackers could use the trusted application domain to redirect users to fraudulent websites.
2. **User Deception:** Users may trust the original application URL and fail to recognize the external destination.
3. **Malicious Website Redirection:** Users could be redirected to websites hosting malicious or deceptive content.
4. **Credential Theft Risk:** The redirect could be abused to direct users to fake login pages designed to collect credentials.

## Remediation
1. **Strict URL Validation:** Validate the `redir` parameter against a predefined allowlist of trusted destinations.
2. **Reject External Destinations:** Block untrusted external domains and protocol-relative redirect URLs.
3. **Normalize Redirect Values:** Decode and normalize nested or encoded redirect values before validation.
4. **Use Safe Internal Paths:** Prefer predefined relative paths instead of accepting arbitrary redirect destinations.
5. **Implement Safe Fallbacks:** Redirect users to a trusted internal page when the supplied destination fails validation.
