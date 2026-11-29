## Stored XSS - Forum Profile Signature

## Description

A Stored Cross-Site Scripting (XSS) vulnerability was identified in the Profile Signature functionality of `forum.pwnedbox.site`. The application allows user-controlled HTML to be stored and rendered without proper sanitization, enabling JavaScript execution when the saved signature is displayed.

**Affected URL:** [https://forum.pwnedbox.site/](https://forum.pwnedbox.site/)\
**HTTP Method:** POST (profile save operation; exact request not captured)\
**Affected Parameter:** Profile Signature

## Steps to Reproduce

1. Open [https://forum.pwnedbox.site/](https://forum.pwnedbox.site/) and navigate to **My Profile**.
2. Locate the **Signature** field in the Profile settings.
3. Enter the following payload:
   ```
   "hakama"><Img src=x onerror=prompt(2)>
   ```
4. Click **Save Profile** to store the signature.
5. Navigate to a page where the saved profile signature is displayed.
6. Observe the JavaScript prompt displaying `2`.

## POC (Proof of Concept)

**Affected URL:** [https://forum.pwnedbox.site/](https://forum.pwnedbox.site/)

**HTTP Method:** POST (profile save operation; exact request not captured)

**Vulnerable Parameter:** Profile Signature

**Payload:**

```
"hakama"><Img src=x onerror=prompt(2)>
```

**Request Parameter:**

```
Signature="hakama"><Img src=x onerror=prompt(2)>
```

**Observed Result:**

The application stores the supplied payload in the user's profile signature and renders the saved content as HTML. When the affected signature is displayed, the injected image element triggers its `onerror` event handler, resulting in JavaScript execution.

A browser prompt displaying `2` confirms successful Stored XSS execution.

**Screenshot:**

<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/bfaec37b-e21c-43fd-bf1f-61d073590af5" />

<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/58356d94-84a0-4fcf-91b8-aa50ad4670d9" />

## Impact

- JavaScript can execute in the browsers of users viewing the affected profile content.
- An attacker may manipulate displayed forum content or inject phishing elements.
- Depending on application security controls, the vulnerability may expose information or enable unauthorized actions within a victim's session.

## Remediation

1. Sanitize user-supplied profile signatures using a trusted HTML sanitization library.
2. Apply context-aware output encoding when rendering stored user content.
3. Remove or block dangerous HTML elements and event-handler attributes such as `onerror`.
