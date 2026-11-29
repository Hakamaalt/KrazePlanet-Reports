## Open Redirect via "next" parameter in third-party authentication

## Description
**Affected URL:** `https://immediately.pwnedbox.site/`

The application's login functionality is vulnerable to an Open Redirect through the `next` parameter. By replacing the intended internal destination with a crafted external URL, an attacker can cause users to be redirected to an external website after authentication.

## Steps to Reproduce
1. Open `https://immediately.pwnedbox.site/`.
2. Click **Sign in to start translating**.
3. Observe that the login URL contains the `next=/dashboard` parameter.
4. Modify the parameter value to `next=////bing.com`.
5. Complete the sign-in process.
6. Observe that the browser redirects to Bing instead of the intended dashboard.

## POC (Proof of Concept)

**Lab Address:**
```text id="c7v4mx"
https://immediately.pwnedbox.site/
```

**HTTP Method:** GET

**Affected Endpoint:** `/accounts/login/`

**Vulnerable Parameter:** `next`

**Payload:**
```text id="p5n2ka"
////bing.com
```

**Crafted URL:**
```text id="u8q3wb"
https://immediately.pwnedbox.site/accounts/login/?next=////bing.com
```

**Observed Result:**

After successful authentication, the application redirects the browser to Bing instead of the intended internal dashboard. This confirms that the `next` parameter accepts an external redirect destination without adequate validation.

**Screenshot:**

<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/8da1b578-4d95-48cd-a29f-65c8849c4650" />

<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/002e7805-f2ee-40dc-be0d-9f1fa6e7b383" />

<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/cd85c76e-b2e0-4ce9-9f09-9ec1f788d6d5" />

## Impact
1. **Phishing Attacks:** Attackers can create deceptive links using the trusted application domain to redirect users to fraudulent websites.
2. **Credential Theft Risk:** Users may be redirected to fake login pages designed to collect their credentials.
3. **User Deception:** The trusted application domain in the original URL can make malicious links appear legitimate.
4. **Social Engineering:** The redirect can be abused to make phishing campaigns and other deceptive links more convincing.

## Remediation
1. **Validate Redirect Destinations:** Allow only predefined and trusted internal paths for post-authentication redirects.
2. **Block External URLs:** Reject arbitrary external destinations and protocol-relative URL values.
3. **Normalize URL Inputs:** Decode and normalize the `next` parameter before validating the redirect destination.
4. **Use Safe Relative Paths:** Prefer predefined internal routes instead of accepting arbitrary user-controlled URLs.
5. **Implement a Safe Fallback:** Redirect users to the default dashboard when the supplied destination fails validation.
