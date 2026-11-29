## Stored Cross-Site Scripting (XSS) in Movie Viewer Reactions

## Description

A Stored Cross-Site Scripting (XSS) vulnerability was identified in the Movie Viewer Reactions functionality of `netflix.pwnedbox.site`. The application accepts user-controlled HTML through the **Share Your Thoughts & Reactions** field without adequate sanitization. The submitted content is stored and subsequently rendered on the movie details page, allowing the injected JavaScript to execute when the page is viewed.

**Affected URL:** https://netflix.pwnedbox.site/101

**HTTP Method:** POST

**Affected Field:** Share Your Thoughts & Reactions

## Steps to Reproduce

1. Open the movie details page: https://netflix.pwnedbox.site/101.
2. Locate the **Share Your Thoughts & Reactions** field.
3. Enter the following payload:

   ```html
   hakama'"<><Script>prompt(1)</Script>
   ```

4. Click **Post Reaction & Feeling** to submit the reaction.
5. Reload or revisit the movie details page.
6. Observe the JavaScript prompt displaying `1`.

## POC (Proof of Concept)

**Lab Address:** https://netflix.pwnedbox.site/101

**HTTP Method:** POST

**Vulnerable Field:** Share Your Thoughts & Reactions

**Payload:**
```html
hakama'"<><Script>prompt(1)</Script>
```

**Request Parameter:**

The exact backend parameter name and raw HTTP request were not captured. The payload was submitted through the Share Your Thoughts & Reactions field.

**Observed Result:**

The application stores the submitted payload as a viewer reaction and renders the saved content on the movie details page. When the page is revisited, the injected JavaScript executes and triggers a browser prompt displaying `1`.

This confirms successful Stored Cross-Site Scripting through the reaction/comment functionality.

**Screenshot:**

<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/a99e5529-545d-46bd-bed2-1ebfdfe9459a" />

<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/f960a556-5c8d-44ee-9f2a-6bbf9aa5c32c" />

## Impact

- An attacker may execute unauthorized JavaScript in the browsers of users viewing the affected movie page.
- Malicious scripts may manipulate movie details or reaction content and display deceptive elements, potentially enabling phishing attacks.
- Depending on application security controls, the vulnerability may be exploited to perform unauthorized actions within a victim's authenticated session.

## Remediation

1. Apply context-aware output encoding to the reaction content before rendering it on the movie details page.
2. Sanitize user-submitted content using a trusted HTML sanitization library to prevent unsafe HTML and script injection.
3. Implement a restrictive Content Security Policy (CSP) as an additional security measure against unauthorized JavaScript execution.
