## CodeShack - Race Condition in OTP Resend Limit Bypass

## Description

A Race Condition vulnerability was identified in the OTP resend functionality of the application hosted at `counter.pwnedbox.site`. By submitting multiple resend requests concurrently to `/resend.php`, an authenticated user can potentially bypass the configured resend restriction, resulting in multiple verification-code emails being delivered despite the resend limit being reached.

## Steps to Reproduce

1. Open `https://counter.pwnedbox.site/` and navigate to the OTP verification page.
2. Intercept the `POST /resend.php` request using Burp Suite.
3. Send the intercepted request to Burp Repeater.
4. Create multiple copies of the request and add them to a parallel request group.
5. Configure the requests to execute simultaneously and send them.
6. Examine the server responses for resend-limit information.
7. Check the registered email inbox and observe whether multiple verification-code emails have been received.

## POC (Proof of Concept)

**Lab Address:** https://counter.pwnedbox.site/

**HTTP Method:** POST

**Affected Endpoint:** `/resend.php`

**Request:**

```http
POST /resend.php HTTP/1.1
Host: counter.pwnedbox.site
Cookie: PHPSESSID=<valid-session>
Content-Length: 0
```

**Observed Response:**

```json
{
  "status": 200,
  "success": true,
  "message": "A new 6-digit verification code has been sent to your email.",
  "resend_count": 3,
  "remaining_resends": 0,
  "cooldown_seconds": 30
}
```

**Testing Method:**

Multiple OTP resend requests were configured in Burp Suite Repeater and submitted concurrently using a parallel request group. The resulting server responses and received emails were examined to verify whether the resend restriction was properly enforced.

**Observed Result:**

The server response indicated that the resend limit had been reached, with `remaining_resends: 0` and a cooldown of 30 seconds. However, the TempMail inbox received multiple verification-code emails from CodeShack following the concurrent requests.

This indicates that concurrent resend requests may bypass the intended OTP resend restriction, allowing multiple verification-code emails to be delivered despite the configured limit.

**Screenshot:**

<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/34f08c98-ca8c-4bc2-bed2-b9dbed61eb3a" />

<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/94353839-3ee6-480b-a651-b8c06c57a29f" />

## Impact

1. An attacker could trigger excessive OTP emails to a target user's email address through concurrent resend requests.
2. Repeated email delivery could cause email flooding and inconvenience to legitimate users.
3. Uncontrolled OTP generation could increase email delivery costs and application resource consumption.
4. The vulnerability could undermine the reliability of the OTP verification and resend restriction mechanism.

## Remediation

1. Update OTP resend counters atomically to ensure concurrent requests cannot bypass the configured limit.
2. Perform resend-limit validation and OTP generation within a concurrency-safe database transaction.
3. Apply appropriate database locking to prevent multiple simultaneous requests from processing the same resend operation.
4. Enforce rate limits and cooldowns using server-side controls associated with the user, email address, session, and IP address.
5. Reject additional resend requests once the configured limit is reached, regardless of how many requests arrive simultaneously.
