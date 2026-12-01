## OTP Verification Bypass via Response Manipulation

## Description
**Affected URL:** https://verify.pwnedbox.site/

The email verification process appears to trust the verification status returned to the client. By modifying the server response in Burp Suite, an attacker may be able to make the frontend treat an invalid OTP submission as successful and proceed to the application dashboard without completing email verification.

## Steps to Reproduce
1. Register a new account on the application.
2. Retrieve the OTP sent to the registered email address.
3. Submit an incorrect OTP while intercepting the request using Burp Suite.
4. Capture the response from the verification endpoint.
5. Modify the response from `verify: false` to `verify: true` and change the message to `Successful.`
6. Forward the modified response to the browser.
7. Observe that the application proceeds to the dashboard and displays the **Email Verified** status.

## POC (Proof of Concept)

**Lab Address:** https://verify.pwnedbox.site/

**Affected Endpoint:** `/?action=verify`

**HTTP Method:** POST

**Captured Request:**
```http
POST /?action=verify HTTP/2
Host: verify.pwnedbox.site
Content-Type: application/json

{
  "email": "silentcomet68250@patchsec.site",
  "otp": "123456"
}
```

**Actual OTP displayed in the verification email:** `695912`

**Original Server Response:**
```json
{
  "verify": false,
  "message": "Invalid OTP. Please try again."
}
```

**Modified Response:**
```json
{
  "verify": true,
  "message": "Successful."
}
```

**Observed Result:**
- An incorrect OTP (`123456`) was submitted instead of the actual OTP (`695912`).
- The original server response indicated that verification had failed.
- After modifying the response in Burp Suite to indicate successful verification, the application proceeded to the dashboard.
- The dashboard displayed the **Email Verified** status.

**Screenshot:**

<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/2e3b3438-cfa8-4e62-920e-4b9de7f2295b" />

<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/75c76f7f-540e-423a-ae7e-c9748a4c21f4" />

<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/bc541cb7-6cf3-4c01-87a6-539e2cab2c4b" />

<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/3f9da1bd-6b90-446f-96eb-d86998df97bc" />

## Impact
- The frontend verification flow can potentially be bypassed through response manipulation.
- Users may be shown as email-verified without successfully completing OTP verification.
- If the application relies on this client-side verification state, features restricted to verified users may become accessible.

The supplied evidence demonstrates a frontend verification-flow bypass; it does not independently establish that backend-protected operations can also be accessed without valid verification.

## Remediation
1. Maintain and enforce OTP verification status exclusively on the server.
2. Do not rely on client-side responses to establish an account's verification status.
3. Ensure every protected backend endpoint independently checks the user's server-side verification state.
4. Update the account's verified status only after successful server-side OTP validation.
5. Implement OTP expiration, attempt limits, and one-time-use validation.
