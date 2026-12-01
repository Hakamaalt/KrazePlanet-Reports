## Hacker101 CTF - Race Condition in Flag Submission

## Description

A Race Condition vulnerability was identified in the flag submission functionality of the application hosted at `dropper.pwnedbox.site`. By submitting multiple identical requests concurrently to `/submit.php`, an authenticated user can bypass duplicate-submission protection and receive multiple points for a single valid flag.

## Steps to Reproduce

1. Log in to `https://dropper.pwnedbox.site/` and navigate to the flag submission section.
2. Enter a valid flag and intercept the submission request using Burp Suite.
3. Send the intercepted request to Burp Repeater.
4. Create multiple copies of the same flag submission request.
5. Add the requests to a parallel request group and configure them for concurrent execution.
6. Send the requests simultaneously.
7. Navigate to the CTF dashboard and check the updated score.

## POC (Proof of Concept)

**Lab Address:** https://dropper.pwnedbox.site/

**HTTP Method:** POST

**Affected Endpoint:** `/submit.php`

**Vulnerable Parameter:** `flag`

**Submitted Flag:**

```text
FLAG^a1b2c3d4e5f6g7h8^
```

**Request:**

```http
POST /submit.php HTTP/2
Host: dropper.pwnedbox.site
Cookie: PHPSESSID=<valid-session>
Content-Type: application/x-www-form-urlencoded

flag=FLAG%5Ea1b2c3d4e5f6g7h8%5E
```

**Testing Method:**

Multiple identical flag submission requests were configured in Burp Suite Repeater and executed concurrently using a parallel request group.

**Observed Result:**

The application processed concurrent submissions of the same valid flag and awarded points multiple times.

- Expected reward: 1 point
- Actual score displayed: 9 / 1
- The dashboard displayed the `Race Triggered` indicator.
- Multiple concurrent submissions resulted in additional points being credited for a single flag.

This confirms that the duplicate flag submission protection can be bypassed through concurrent requests.

**Screenshot:**

<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/9aeb33a4-4e3b-44f6-8896-17762329a7ea" />

<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/54a04727-2f72-4061-bc68-ecc9915a0174" />

## Impact

1. An attacker could obtain multiple points for submitting a single valid flag.
2. The vulnerability allows bypassing the intended one-time flag submission restriction.
3. CTF scores and leaderboard rankings could be manipulated, giving an unfair advantage to an attacker.
4. Point-based rewards or access thresholds could potentially be reached earlier through duplicate submissions.

## Remediation

1. Process flag validation and point allocation within a single atomic database transaction.
2. Enforce a unique database constraint on the combination of user ID and flag ID.
3. Verify whether the user has already submitted the flag before awarding points.
4. Implement concurrency-safe processing to prevent simultaneous requests from generating duplicate rewards.
5. Use idempotent submission handling to ensure that repeated requests for the same flag are processed only once.
