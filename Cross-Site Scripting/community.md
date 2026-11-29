## Reflected XSS - Community Registration

## Description

A Reflected Cross-Site Scripting (XSS) vulnerability was identified in the Community Registration functionality of `community.pwnedbox.site`. The application processes user-controlled input from the Organization / Institution field without adequate sanitization, allowing injected HTML and JavaScript to execute in the browser. Successful execution was confirmed through a browser prompt displaying `6`.

**Affected URL:** https://community.pwnedbox.site/

**HTTP Method:** POST (form submission; exact request not captured)

**Affected Parameter:** Organization / Institution

## Steps to Reproduce

1. Open https://community.pwnedbox.site/.
2. Navigate to the Community Registration form.
3. Locate the **Organization / Institution** field.
4. Enter the following payload:

   ```html
   "hakama'"><Img sRc=x onerror=prompt(6)>
   ```

5. Complete the remaining required fields and submit the registration form.
6. Observe the browser prompt displaying `6`.

## POC (Proof of Concept)

**Lab Address:** https://community.pwnedbox.site/

**HTTP Method:** POST (form submission; exact request not captured)

**Vulnerable Parameter:** Organization / Institution

**Payload:**

```html
"hakama'"><Img sRc=x onerror=prompt(6)>
```

**Request Parameter:**

```text
Organization / Institution = "hakama'"><Img sRc=x onerror=prompt(6)>
```

**Observed Result:**

The application processes the submitted payload without properly sanitizing the user-controlled input. The injected image element is interpreted as HTML, and its `onerror` event handler executes JavaScript when the image fails to load.

A browser prompt displaying `6` appears, confirming successful JavaScript execution. Afterward, the application displays an incorrect CAPTCHA error.

**Screenshot:**

<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/32d91d0d-ea1e-4219-9c18-1aa9979c0da3" />

<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/b364b4a5-e013-4819-b65b-f5f494c5e141" />

## Impact

- An attacker may execute unauthorized JavaScript in the browser of a user interacting with the vulnerable registration functionality.
- The vulnerability may be exploited to manipulate page content or inject malicious elements, potentially enabling phishing attacks.
- Depending on the application's session and security controls, an attacker may attempt unauthorized actions using the victim's active session.

## Remediation

1. Apply context-aware output encoding to user-controlled input before rendering it in the browser.
2. Validate and sanitize the Organization / Institution field to prevent unintended HTML and event-handler injection.
3. Implement a restrictive Content Security Policy (CSP) as an additional security layer to reduce the impact of script injection.
