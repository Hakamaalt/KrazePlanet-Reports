## Open Redirect via URL Parameter

## Description
The application at `https://redirect.pwnedbox.site/` is vulnerable to an Open Redirect through the `url` parameter. An attacker can manipulate this parameter to redirect users from the trusted application domain to an arbitrary external website without requiring authentication.

**Affected URL:** https://redirect.pwnedbox.site/  
**HTTP Method:** GET  
**Affected Parameter:** `url`  
**Authentication Required:** No

## Steps to Reproduce
1. Navigate to `https://redirect.pwnedbox.site/`.
2. Modify the `url` parameter to specify an external destination:

   ```text
   https://redirect.pwnedbox.site/?url=https://google.com
   ```

3. Open the crafted URL in a browser.
4. Observe that the application redirects the browser to Google.
5. Verify that the browser address bar displays the external destination instead of the original application domain.

## POC (Proof of Concept)
**Affected Domain:** https://redirect.pwnedbox.site/

**HTTP Method:** GET

**Vulnerable Parameter:** `url`

**Payload:**
```text
https://redirect.pwnedbox.site/?url=https://google.com
```

**Observed Result:**

The application processes the externally supplied destination through the `url` parameter and redirects the browser from `redirect.pwnedbox.site` to `google.com`. This confirms that an external redirect destination can be controlled by manipulating the parameter.

**Screenshot:**

<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/6aa0233a-cb93-4c80-a2b1-267e066a822c" />

<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/dab2b35e-9895-4b19-9343-ed61430da552" />

<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/2f48b606-56f8-45c3-b974-eb6e46527166" />

## Impact
An attacker could create crafted links that initially appear to originate from the trusted application domain but redirect users to attacker-controlled websites.

Potential consequences include:
- Phishing attacks using links associated with a trusted domain.
- Redirection to fraudulent websites designed to collect login credentials.
- Increased effectiveness of social engineering attacks by abusing the application's domain reputation.

## Remediation
1. Allow redirects only to trusted, predefined destinations.
2. Implement a strict allowlist to validate redirect URLs.
3. Reject unauthorized external destinations.
4. Prefer relative paths for internal redirects instead of accepting arbitrary URLs.
5. Normalize and validate URLs before processing redirects to prevent encoding-based validation bypasses.
6. Restrict accepted URL schemes to approved protocols such as HTTPS.
