## Open Redirect in Logout & Login

## Description
The application allows user-controlled redirect destinations in its login and logout functionality. By manipulating the redirect parameter, an attacker can potentially redirect users from the trusted Expedia domain to an external website.

## Steps to Reproduce
1. Open the Expedia application.
2. Modify the logout redirect parameter to specify an external URL.
3. Visit the crafted URL.
4. Observe the redirection to the specified external destination.

## POC (Proof of Concept)

**Logout:**
```text
https://expedia.pwnedbox.site/?logout=https://google.com
```

**Observed Result:**
The application redirects the user to the external destination specified through the crafted URL, demonstrating an Open Redirect issue.

**Screenshot:**

<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/12134ddf-226c-4cc8-a082-0b2a46e367ac" />

<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/dd73fe47-72ab-464a-bfba-bd66e3164593" />

## Impact
1. **Phishing Attacks:** Attackers could redirect users to fraudulent websites while using the trusted Expedia domain in the initial link.
2. **User Deception:** Users may trust the original domain and fail to recognize that they are being redirected to an untrusted destination.
3. **Malicious Content Exposure:** Users could be redirected to websites hosting malicious or deceptive content.

## Remediation
1. **Validate Redirect URLs:** Accept only predefined and trusted redirect destinations.
2. **Use Allowlisting:** Restrict redirect destinations to approved internal paths or domains.
3. **Reject External URLs:** Block arbitrary user-supplied URLs, including external domains.
4. **Apply Validation Consistently:** Enforce the same redirect validation across both login and logout functionality.
5. **Avoid Direct User Input:** Do not use user-controlled parameters directly as redirect destinations.
