## Email Verification code bypass in account registration process

## Description

**Affected URL:** https://hackers.pwnedbox.site/

The email verification process is vulnerable to response manipulation during account registration. When an incorrect OTP (`123456`) is submitted, the server initially returns a failed verification response. However, by modifying the response in Burp Suite to indicate successful verification, the application accepts the verification flow and allows registration to proceed without completing the intended OTP verification.

## Steps to Reproduce

1. Open https://hackers.pwnedbox.site/ and complete the registration steps until email verification.
2. Enter the OTP `123456` instead of the actual verification code.
3. Intercept the verification request and response using Burp Suite.
4. Observe the original response indicating that the OTP is incorrect or expired.
5. Modify the JSON response by changing `"success": false` to `"success": true`.
6. Forward the modified response to the browser.
7. Verify that registration proceeds and the UPchieve dashboard displays the **Email verified** status.

## POC (Proof of Concept)

**Lab Address:** https://hackers.pwnedbox.site/

**Affected Endpoint:** `/api/verify/confirm`

**HTTP Method:** POST

**Submitted Request:**
```http
POST /api/verify/confirm HTTP/2
Host: hackers.pwnedbox.site
Content-Type: application/json

{
  "email": "dustywalrus37850@patchsec.site",
  "code": "123456"
}
```

**Original Server Response:**
```json
{
  "success": false,
  "message": "The verification code you entered is incorrect or has expired."
}
```

**Manipulated Response:**
```json
{
  "success": true,
  "message": "The verification code you entered is correct."
}
```

**Observed Result:**

- The application received the incorrect OTP `123456`.
- The original server response indicated that the verification code was incorrect or expired.
- The response was modified in Burp Suite to return `"success": true`.
- After forwarding the modified response, the application accepted the verification flow.
- Registration proceeded successfully without completing the intended OTP verification.
- The UPchieve dashboard displayed the **Email verified** status.

**Screenshot:**

<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/6c48aa9a-3ebd-4d42-8b90-ad19fd9c6d18" />

<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/3f8c6aab-a499-48b7-98d0-e3b49daf4bb1" />

<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/ae9efec9-33fc-48b4-83d7-7c77dacb4f41" />

<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/279d0e70-1eb8-4efa-a29b-862326bb5d64" />

## Impact

An attacker may bypass the intended email verification process during account registration through response manipulation.

- Complete account registration without successfully verifying the submitted email address.
- Bypass email ownership verification controls.
- Gain access to application functionality intended for email-verified accounts.
- Potentially register accounts using email addresses without proving ownership.

## Remediation

1. Perform OTP validation and verification-state updates exclusively on the server side.
2. Never rely on client-side response values to establish email verification.
3. Maintain verification status securely in the server-side account record or session.
4. Enforce email verification independently on protected backend endpoints.
5. Generate cryptographically secure, unpredictable OTPs for each registration.
6. Implement OTP expiration, attempt limits, and one-time-use validation.
