## Open redirect using checkout_url

## Description
The application at `https://myshopify.pwnedbox.site/` provides URL Redirect functionality that allows redirect destinations to be configured through the admin panel. By configuring `/hakama` to redirect to `https://google.com`, the application can be tested for external redirection through its URL handling functionality.

The logout endpoint was also tested using the `return_url` parameter with the destination `https://checkout.shopify.com/hakama`.

**Affected Domain:** https://myshopify.pwnedbox.site/  
**HTTP Method:** GET  
**Tested Parameter:** `return_url`

## Steps to Reproduce
1. Navigate to `https://myshopify.pwnedbox.site/admin` and log in.
2. Open the URL Redirect settings.
3. Create a redirect using the following values:
   - **Old path:** `/hakama`
   - **Redirect to:** `https://google.com`
4. Save the redirect configuration.
5. Open the following crafted logout URL:

   ```text
   https://myshopify.pwnedbox.site/account/logout?return_url=https://checkout.shopify.com/hakama
   ```

6. Observe the browser navigation and check whether the request reaches the configured external destination.

## POC (Proof of Concept)
**Lab Address:** https://myshopify.pwnedbox.site/

**HTTP Method:** GET

**Tested Parameter:** `return_url`

**URL Redirect Configuration:**
```text
Old path: /hakama
Redirect to: https://google.com
```

**Crafted URL:**
```text
https://myshopify.pwnedbox.site/account/logout?return_url=https://checkout.shopify.com/hakama
```

**Observed Result:**

The admin panel allows the old path `/hakama` to be mapped to the external destination `https://google.com`. Additionally, the logout URL contains a `return_url` parameter pointing to `https://checkout.shopify.com/hakama`.

The configured redirect and the logout URL demonstrate the tested external redirect behavior. The final redirect destination should be confirmed from the browser navigation before claiming that the logout flow successfully redirects to Google.

**Screenshot:**

<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/04458ae0-2e89-45ac-b94c-ee26e19ccaf2" />

<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/f7a564bc-1630-4863-8bed-696ff150cfa1" />

<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/f08c22a1-b554-417e-b4ca-88d68dbbecbd" />

## Impact
If an attacker can trigger the external redirect through a crafted application URL, it may be abused to:

- Redirect users from a trusted application-related domain to external websites.
- Distribute deceptive links that appear to originate from a legitimate service.
- Facilitate phishing and credential theft through fraudulent destination pages.
- Abuse the application's domain reputation for social engineering attacks.

## Remediation
1. Restrict redirect destinations to a strict allowlist of trusted domains.
2. Reject arbitrary external URLs supplied through redirect parameters.
3. Validate and normalize redirect destinations before processing them.
4. Prevent user-controlled external destinations from being used in logout flows.
5. Prefer fixed internal destinations after logout instead of accepting arbitrary redirect URLs.
