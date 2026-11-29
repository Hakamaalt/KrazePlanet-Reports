## Stored Cross-Site Scripting (XSS) in Vulnerability Report Fields

## Description

A Stored Cross-Site Scripting (XSS) vulnerability was identified in the vulnerability report submission functionality of `hackerone.pwnedbox.site`. The application accepts and stores unsanitized HTML input through the Title, Description, and Impact fields. When a submitted report is opened from the dashboard, the injected JavaScript executes in the browser, confirming successful Stored XSS.

**Affected URL:** https://hackerone.pwnedbox.site/index.php?view=submit

**HTTP Method:** POST

**Affected Parameters:** `title`, `description`, `impact`

## Steps to Reproduce

1. Open https://hackerone.pwnedbox.site/index.php?view=submit.
2. Navigate to the vulnerability report submission form.
3. Enter the following payloads in the respective fields:

   **Title:**
   ```html
   hakama'"<Script>prompt(1)</Script>
   ```

   **Description:**
   ```html
   hakama'"<Script>prompt(2)</Script>
   ```

   **Impact:**
   ```html
   hakama'"<Script>prompt(3)</Script>
   ```

4. Submit the vulnerability report.
5. Navigate to the dashboard and open the submitted report.
6. Observe the JavaScript prompt dialogs displaying `1`, `2`, and `3`.

## POC (Proof of Concept)

**Lab Address:** https://hackerone.pwnedbox.site/

**HTTP Method:** POST

**Vulnerable Parameters:** `title`, `description`, `impact`

**Payloads:**

**Title:**
```html
hakama'"<Script>prompt(1)</Script>
```

**Description:**
```html
hakama'"<Script>prompt(2)</Script>
```

**Impact:**
```html
hakama'"<Script>prompt(3)</Script>
```

**Request Parameters:**
```http
title=hakama'"<Script>prompt(1)</Script>
description=hakama'"<Script>prompt(2)</Script>
impact=hakama'"<Script>prompt(3)</Script>
```

**Observed Result:**

The application stores the submitted payloads in the vulnerability report. When the report is subsequently opened from the dashboard, the injected JavaScript is executed while rendering the stored field values.

Separate browser prompt dialogs displaying `1`, `2`, and `3` confirm successful Stored XSS execution through the Title, Description, and Impact fields.

**Screenshot:**

<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/3dcfab5e-56ca-411a-841d-847a1f77284d" />

<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/3e1f39e0-83f5-4cc5-bd86-7ff7b6080ee1" />

## Impact

- An attacker may execute unauthorized JavaScript in the browsers of users viewing the affected vulnerability report.
- Malicious scripts may manipulate report content or display deceptive elements, potentially enabling phishing attacks.
- Depending on session protections, the vulnerability may also be used to perform unauthorized actions within the application.

## Remediation

1. Apply context-aware output encoding to the Title, Description, and Impact fields before displaying stored report content.
2. Sanitize user-submitted HTML using a trusted sanitization library and prevent execution of scripts and unsafe HTML elements.
3. Implement a restrictive Content Security Policy (CSP) as an additional layer of protection against injected JavaScript.
