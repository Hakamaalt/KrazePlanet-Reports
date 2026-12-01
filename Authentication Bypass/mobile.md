## Phone OTP Bypass via Response Manipulation

## Description
**Affected URL:** https://mobile.pwnedbox.site/

The phone OTP verification flow appears to trust the verification status received by the frontend. By modifying the server response in Burp Suite from `verify: false` to `verify: true`, the application proceeds to the dashboard despite an incorrect OTP.

## Steps to Reproduce
1. Register an account and receive the OTP through the simulated SMS inbox.
2. Enter an incorrect OTP and intercept the verification request using Burp Suite.
3. Forward the request and capture the server response.
4. Modify the response from `"verify": false` to `"verify": true` and change the message to `"Successful."`.
5. Forward the modified response to the browser.
6. Observe that the application proceeds to the dashboard and displays **Number Verified**.

## POC (Proof of Concept)

**Lab Address:** https://mobile.pwnedbox.site/

**Affected Endpoint:** `/?action=verify`

**HTTP Method:** POST

**Captured Request:**
```http
POST /?action=verify HTTP/2
Host: mobile.pwnedbox.site
Content-Type: application/json

{
  "phone": "+919824376543",
  "otp": "123456"
}
```

**Actual OTP displayed in SMS:** `715049`

**Original Server Response:**
```json
{
  "verify": false,
  "message": "Incorrect OTP. Please try again."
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
- The submitted OTP (`123456`) did not match the actual OTP (`715049`).
- The original server response correctly rejected the incorrect OTP.
- After modifying the response in Burp Suite to return `"verify": true`, the application proceeded to the dashboard.
- The dashboard displayed the **Number Verified** status.
- Subsequent requests to `/?action=get_addresses` and `/?action=get_orders` were observed.

**Screenshot:**

<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/3ef63cbc-072d-4d55-85c8-dabada386e80" />

<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/59767c5d-bc43-46d4-a41a-b5b42dae0ecb" />

<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/ef6ba8c6-f332-489d-8f70-dc6494d3eb00" />

<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/9512b783-0d35-4156-993d-797c264ced2d" />

## Impact
- An attacker may bypass the frontend phone-verification workflow by manipulating the response.
- The application may display a verified account state without successful OTP verification.
- Features exposed through the frontend after verification may become accessible.

**Note:** The supplied evidence confirms a client-side verification-flow bypass. Server-side authorization bypass on protected API endpoints has not been independently confirmed.

## Remediation
1. Maintain phone verification status exclusively on the server.
2. Never rely on client-side response values to establish account verification.
3. Validate the verified status on every backend endpoint that requires phone verification.
4. Issue authenticated server-side session state only after successful OTP validation.
5. Implement OTP expiration, attempt limits, and one-time-use validation.
