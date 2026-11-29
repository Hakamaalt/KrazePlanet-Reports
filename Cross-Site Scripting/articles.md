## Stored XSS - Community Events Functionality

## Description

A Stored Cross-Site Scripting (XSS) vulnerability was identified in the Community Events functionality of `articles.pwnedbox.site`. The application accepts and stores user-controlled input through the Event Title, Event Date & Time, and Event Description fields without adequate sanitization. The injected JavaScript is executed when the saved event content is rendered in the Scheduled Events section, confirming successful Stored XSS.

**Affected URL:** https://articles.pwnedbox.site/index.php

**HTTP Method:** POST (event creation)

**Affected Parameters:** Event Title, Event Date & Time, Event Description (exact parameter names not identified)

## Steps to Reproduce

1. Open https://articles.pwnedbox.site/index.php.
2. Navigate to the **Community Events** section.
3. Enter the following payloads into the respective fields:

   **Event Title:**
   ```html
   hakama'"<><ScRiPt>prompt(1)</ScRiPt>
   ```

   **Event Date & Time:**
   ```html
   hakama'"<><ScRiPt>prompt(2)</ScRiPt>
   ```

   **Event Description:**
   ```html
   hakama'"<><ScRiPt>prompt(3)</ScRiPt>
   ```

4. Click **Publish Event** to submit the event.
5. Navigate to the **Scheduled Events** section where the submitted event is displayed.
6. Observe the JavaScript prompt triggered by the stored payload.

## POC (Proof of Concept)

**Lab Address:** https://articles.pwnedbox.site/index.php

**HTTP Method:** POST

**Vulnerable Inputs:** Event Title, Event Date & Time, Event Description

**Payloads:**

**Event Title:**
```html
hakama'"<><ScRiPt>prompt(1)</ScRiPt>
```

**Event Date & Time:**
```html
hakama'"<><ScRiPt>prompt(2)</ScRiPt>
```

**Event Description:**
```html
hakama'"<><ScRiPt>prompt(3)</ScRiPt>
```

**Request Parameter:**

The payloads were submitted through the event creation form using a POST request. The exact parameter names and complete request body were not captured.

**Crafted URL:**
```text
https://articles.pwnedbox.site/index.php
```

No standalone crafted GET URL is required because the payloads are stored through the event creation functionality and execute when the saved content is rendered.

**Observed Result:**

The application successfully creates the community event and displays the submitted content in the Scheduled Events section. The stored script payloads are interpreted by the browser, resulting in JavaScript execution.

Browser prompts displaying `1` and `3` were observed, confirming successful Stored XSS execution through the event content.

**Screenshot:**

<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/59d67acb-96bd-4cfe-9736-30852aaf4642" />

<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/bc2a96b3-3d97-418c-9856-83fd4720b84b" />

## Impact

- An attacker may execute unauthorized JavaScript in the browsers of users viewing the affected community event.
- Malicious scripts may be used to manipulate event content or inject deceptive elements, potentially enabling phishing attacks.
- Depending on application security controls, the vulnerability may expose users to unauthorized actions or sensitive information disclosure.

## Remediation

1. Sanitize the Event Title, Event Date & Time, and Event Description fields using a trusted HTML sanitization library before storing user-submitted content.
2. Apply context-aware output encoding when rendering stored event information to prevent user input from being interpreted as executable HTML or JavaScript.
3. Implement a restrictive Content Security Policy (CSP) to provide an additional layer of protection against script execution.
