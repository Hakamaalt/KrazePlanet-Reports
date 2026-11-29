## Stored XSS - Support Ticket

## Description

A Stored Cross-Site Scripting (XSS) vulnerability was identified in the Support Ticket functionality of `digitalocean.pwnedbox.site`. The application stores user-controlled input submitted through the Subject and Description fields without adequate sanitization or output encoding. When the saved ticket content is displayed on the Support Tickets page, the injected JavaScript executes in the browser.

**Affected URL:** https://digitalocean.pwnedbox.site/index.php?view=tickets

**HTTP Method:** POST

**Affected Parameters:** `subject`, `description`

## Steps to Reproduce

1. Log in to the application and navigate to the **Create Support Ticket** page.
2. Enter the following payload in the **Subject** field:

   ```html
   hakama'"<><ScRiPt>prompt(1)</ScRiPt>
   ```

3. Enter the following payload in the **Description** field:

   ```html
   hakama'"<><ScRiPt>prompt(2)</ScRiPt>
   ```

4. Submit the support ticket.
5. Navigate to the **Support Tickets** page.
6. Observe the JavaScript prompts displaying `1` and `2` when the stored ticket content is rendered.

## POC (Proof of Concept)

**Lab Address:** https://digitalocean.pwnedbox.site/

**HTTP Method:** POST

**Vulnerable Parameters:** `subject`, `description`

**Payloads:**

**Subject:**
```html
hakama'"<><ScRiPt>prompt(1)</ScRiPt>
```

**Description:**
```html
hakama'"<><ScRiPt>prompt(2)</ScRiPt>
```

**Request Parameters:**
```text
subject=hakama'"<><ScRiPt>prompt(1)</ScRiPt>
description=hakama'"<><ScRiPt>prompt(2)</ScRiPt>
```

**Observed Result:**

The application successfully stores the submitted payloads in the support ticket. When the Support Tickets page renders the saved ticket content, the injected scripts execute in the browser.

Two separate JavaScript prompts displaying `1` and `2` confirm successful Stored XSS execution through both the Subject and Description fields.

**Screenshot:**

<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/7033b3f3-a8d5-46bf-b0a5-b716266000ed" />

<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/6a82d311-1ce3-4b7b-b5ae-ba3a8b1a8948" />

## Impact

- An attacker may execute unauthorized JavaScript in the browsers of users viewing the affected support tickets.
- Malicious scripts may be used to manipulate ticket content or display fraudulent elements, potentially enabling phishing attacks.
- Multiple users accessing the affected ticket may be exposed to the injected script, with possible unauthorized actions depending on session protections.

## Remediation

1. Apply context-aware output encoding to the Subject and Description fields before rendering stored ticket content.
2. Use a trusted HTML sanitization library if HTML input is required, and remove unsafe tags and event handlers.
3. Implement a restrictive Content Security Policy (CSP) to provide additional protection against unauthorized script execution.
