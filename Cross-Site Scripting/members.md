## Stored XSS - Product Review Functionality

## Description

A Stored Cross-Site Scripting (XSS) vulnerability was identified in the Product Review functionality of `members.pwnedbox.site`. The application accepts and stores user-controlled HTML in the review input fields without adequate sanitization. When the product page is subsequently loaded, the injected JavaScript executes in the browser, confirming successful Stored XSS.

**Affected URL:** https://members.pwnedbox.site/index.php?product_id=3

**HTTP Method:** POST (review submission; exact request not captured)

**Affected Parameter:** Detailed Review Comments (exact parameter name not identified)

## Steps to Reproduce

1. Open the product page: https://members.pwnedbox.site/index.php?product_id=3.
2. Navigate to the **Write a Customer Review** section.
3. Locate the **Detailed Review Comments** field.
4. Enter the following payload:

   ```html
   hakama'"<><ScRiPt>prompt(1)</ScRiPt>
   ```

5. Submit the product review.
6. Reload or revisit the product page where the submitted review is displayed.
7. Observe the JavaScript prompt displaying `1`.

## POC (Proof of Concept)

**Lab Address:** https://members.pwnedbox.site/index.php?product_id=3

**HTTP Method:** POST

**Vulnerable Input:** Detailed Review Comments

**Payload:**

```html
hakama'"<><ScRiPt>prompt(1)</ScRiPt>
```

**Request Parameter:**

The exact POST parameter name and request body were not captured. The payload was submitted through the Detailed Review Comments field.

**Observed Result:**

The application stores and renders the submitted review content. When the product page is revisited and the saved review is displayed, the injected script executes and triggers a browser prompt displaying `1`.

This confirms successful Stored Cross-Site Scripting through the product review functionality.

**Screenshot:**

<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/3113b906-3d25-4676-802a-d067fd9af391" />

<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/84e99a04-1c8e-48a5-8acb-be38896ee88c" />

## Impact

- An attacker may execute arbitrary JavaScript in the browsers of users viewing the affected product review.
- Malicious scripts may be used to manipulate page content or display deceptive elements, potentially enabling phishing attacks.
- Depending on session protections and application security controls, the vulnerability may expose users to unauthorized actions or sensitive information disclosure.

## Remediation

1. Sanitize user-submitted review content using a trusted HTML sanitization library, allowing only explicitly permitted HTML elements and attributes.
2. Apply context-aware output encoding whenever stored review content is rendered on the product page.
3. Implement a restrictive Content Security Policy (CSP) to provide an additional layer of protection against script execution.
