## Stored XSS - Article Content

## Description

A Stored Cross-Site Scripting (XSS) vulnerability was identified in the article publishing functionality of the Quill application hosted at `cms.pwnedbox.site`. During testing, three different JavaScript confirmation payloads were used in the Article Description field. The application stored and rendered the injected content, but only the payload using `confirm(2)` successfully triggered JavaScript execution.

## Steps to Reproduce

1. Log in to `https://cms.pwnedbox.site/`.
2. Navigate to the **Write** section and create a new article.
3. Test the following payloads individually in the Description field:

   **Payload 1:**
   ```html
   hakama'"><ImG src=x onerror=confirm(1)>
   ```

   **Payload 2:**
   ```html
   hakama'"><ImG src=x onerror=confirm(2)>
   ```

   **Payload 3:**
   ```html
   hakama'"><ImG src=x onerror=confirm(3)>
   ```

4. Publish the article.
5. Navigate to the **My Articles** page.
6. Observe that only the payload containing `confirm(2)` triggers the JavaScript confirmation dialog.

## POC (Proof of Concept)

**Lab Address:** https://cms.pwnedbox.site/

**Affected Functionality:** Article Creation and Publishing

**Vulnerable Input:** Article Description

**Tested Payloads:**

```html
hakama'"><ImG src=x onerror=confirm(1)>
hakama'"><ImG src=x onerror=confirm(2)>
hakama'"><ImG src=x onerror=confirm(3)>
```

**Observed Result:**

Three different payloads using `confirm(1)`, `confirm(2)`, and `confirm(3)` were tested. However, only the payload containing `confirm(2)` successfully triggered JavaScript execution and displayed a confirmation dialog containing `2` when the My Articles page was loaded.

This confirms Stored XSS in the article publishing functionality.

**Screenshot:**

<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/5ac5ab8c-c003-4926-b37c-20cb6a41ee5b" />

<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/7690d571-0edd-4165-8aa8-a69d19532696" />

<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/0c7a6f8d-9bcf-4dda-8f6f-ca85114d341e" />

## Impact

1. An attacker could execute JavaScript in the browser of users viewing the affected article.
2. The vulnerability could potentially be abused to perform unauthorized actions under a victim's authenticated session.
3. Information accessible to the application's JavaScript context could potentially be exposed.
4. Malicious scripts could manipulate page content or display deceptive information.

## Remediation

1. Apply context-aware output encoding to user-controlled article content before rendering it.
2. If HTML formatting is required, use a trusted HTML sanitization library with a strict allowlist.
3. Remove dangerous event-handler attributes such as `onerror` and restrict unsafe HTML elements.
4. Apply sanitization consistently wherever article descriptions are displayed.
5. Implement a restrictive Content Security Policy (CSP) as an additional security layer.
