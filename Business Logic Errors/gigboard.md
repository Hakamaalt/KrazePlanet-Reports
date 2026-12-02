## Title
Free Trial Abuse via Request Replay and trial_days Tampering Grants Unlimited Pro Access

## Description
**Affected URL:** https://gigboard.pwnedbox.site/

The free trial activation endpoint accepts a client-controlled `trial_days` parameter without properly enforcing the intended seven-day trial limit. By modifying this parameter from `7` to `7000` in a request to `/upgrade/trial`, an authenticated user can activate a Pro trial with an excessively extended duration.

The application confirms the Pro trial activation, grants access to the Pro dashboard, and displays a trial expiry date of **19 April 2054**, demonstrating that the modified duration was reflected in the account's subscription state.

## Steps to Reproduce
1. Log in to https://gigboard.pwnedbox.site/ using a test account.
2. Navigate to the Upgrade page and click **Start 7-Day Free Trial**.
3. Intercept the `POST /upgrade/trial` request using Burp Suite.
4. Observe the original request containing `plan=pro` and `trial_days=7`.
5. Send the request to Burp Suite Repeater and change `trial_days=7` to `trial_days=7000`.
6. Forward the modified request to the application.
7. Observe that the account is upgraded to **Pro (trial)**.
8. Open the dashboard and verify that the trial expiry date is displayed as **19 Apr 2054**.
9. Access the available Pro dashboard features to confirm the upgraded account state.

## POC (Proof of Concept)

**Lab Address:** https://gigboard.pwnedbox.site/

**HTTP Method:** POST

**Affected Endpoint:** `/upgrade/trial`

**Original Request Parameters:**
```http
_csrf=40dbde47c9ba0201438d3865d4c4d523&plan=pro&trial_days=7
```

**Modified Request Parameters:**
```http
_csrf=40dbde47c9ba0201438d3865d4c4d523&plan=pro&trial_days=7000
```

**Request Replay and Tampering:**

The original trial activation request was captured in Burp Suite and replayed after changing the `trial_days` value from `7` to `7000`. The CSRF token and remaining request details were retained.

**Observed Result:**
- The original upgrade request contained `trial_days=7`.
- The modified request submitted `trial_days=7000`.
- The application activated the Pro trial and displayed the Pro account status.
- The dashboard showed **Pro (trial)** as the current plan.
- The subscription panel displayed the trial expiry date as **19 Apr 2054**.
- The account could access the Pro dashboard and its available features.

**Screenshot:**

<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/dc58589e-1888-4c38-9724-bc88612ae219" />

<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/e6ade50a-edc1-469e-97e0-14e114a7d31b" />

## Impact
- Users may obtain an excessively extended Pro trial without paying the intended subscription fee.
- Paid features may remain accessible beyond the intended seven-day promotional period.
- The subscription and trial eligibility restrictions can be circumvented through request parameter tampering.
- Successful exploitation may result in financial and subscription revenue loss.

## Remediation
1. Do not trust the client-supplied `trial_days` parameter.
2. Enforce the trial duration using server-side configuration, with the permitted duration fixed at seven days.
3. Calculate and store trial expiry dates on the server.
4. Enforce one-time trial eligibility and prevent repeated trial activation.
5. Validate subscription status and expiry on every request to Pro-only functionality.
6. Reject unexpected or out-of-range subscription parameters rather than accepting arbitrary values.
