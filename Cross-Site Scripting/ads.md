## Stored XSS in Network Report Name

## Description

A Stored Cross-Site Scripting (XSS) vulnerability was identified in the Report Name field of the New Network Report functionality in the AdPulse application hosted at `ads.pwnedbox.site`. The application stores user-controlled HTML without adequate sanitization or output encoding. When the saved report is rendered, the injected JavaScript executes in the browser.

**Affected URL:** https://ads.pwnedbox.site

**HTTP Method:** POST (report submission)

**Affected Parameter:** Report Name

## Steps to Reproduce

1. Log in to the AdPulse application and navigate to the Reports page.
2. Click **New Network Report**.
3. Locate the **Report Name** field.
4. Enter the following payload:

   ```html
   hakama'"<><Script>prompt(1)</Script>
   ```

5. Complete the remaining required fields.
6. Click **Run & Save Report** to submit the report.
7. Observe the JavaScript prompt displaying `1` after the report is saved.

## POC (Proof of Concept)

**Lab Address:** https://ads.pwnedbox.site

**HTTP Method:** POST

**Vulnerable Parameter:** Report Name

**Payload:**
```html
hakama'"<><Script>prompt(1)</Script>
```

**Request Parameter:**
```http
Report Name=hakama'"<><Script>prompt(1)</Script>
```

**Observed Result:**

The application successfully saves the submitted report containing the injected payload. When the report content is rendered, the embedded JavaScript executes and triggers a browser prompt displaying `1`.

The application also displays a confirmation message indicating that the stored XSS payload may execute when another user views the affected page. This confirms successful Stored Cross-Site Scripting through the Report Name field.

**Screenshot:**

<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/596033a6-8f83-45cd-b87c-fe037f825940" />

<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/a3edc9d5-4293-4da4-a303-03362a9cf727" />

## Impact

- An attacker may execute unauthorized JavaScript in the browsers of users viewing the affected report.
- Malicious scripts may be used to manipulate report content or display fraudulent elements, potentially enabling phishing attacks.
- Depending on session protections, the vulnerability may also allow unauthorized actions or exposure of information accessible within the victim's session.

## Remediation

1. Apply context-aware output encoding to the Report Name field before rendering stored report data.
2. Sanitize user-controlled input and prevent unsafe HTML elements and script execution.
3. Implement a restrictive Content Security Policy (CSP) as an additional layer of protection against XSS attacks.
