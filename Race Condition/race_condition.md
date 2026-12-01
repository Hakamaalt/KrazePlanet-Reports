## Slack - Race Condition in Account Creation Survey (Unlimited Credits)

## Description

A Race Condition vulnerability was identified in the Account Setup Survey reward functionality of the application hosted at `race-condition.pwnedbox.site`. By submitting multiple survey completion requests concurrently, an authenticated user can trigger duplicate reward processing, allowing the account to receive multiple credits for a single survey completion.

## Steps to Reproduce

1. Log in to the application at `https://race-condition.pwnedbox.site/`.
2. Complete the Account Setup Survey and intercept the `POST /survey.php` request using Burp Suite.
3. Send the intercepted request to Burp Repeater.
4. Create a group containing multiple duplicate copies of the survey submission request.
5. Configure the request group to execute the requests in parallel.
6. Send the requests simultaneously.
7. Navigate to the Billing History page and observe the duplicate survey reward entries.

## POC (Proof of Concept)

**Lab Address:** https://race-condition.pwnedbox.site/

**HTTP Method:** POST

**Affected Endpoint:** `/survey.php`

**Request:**

```http
POST /survey.php HTTP/2
Host: race-condition.pwnedbox.site
Cookie: PHPSESSID=<valid-session>
Content-Type: application/x-www-form-urlencoded

done=1&crumb=<value>&referral_options%5B%5D=Airport&referral_options%5B%5D=Radio&interest_options%5B%5D=Work+seamlessly+across+all+devices&interest_options%5B%5D=Improve+productivity&software_options%5B%5D=Google+Hangouts+Chat&software_options%5B%5D=Yammer&company_size=1-9&company_industry=Consumer+Goods
```

**Testing Method:**

Multiple identical survey completion requests were configured in a Burp Suite Repeater group and executed concurrently to trigger simultaneous reward processing.

**Observed Result:**

The application processed multiple concurrent survey submissions and credited the account repeatedly for a single survey completion.

- Expected reward: $100
- Number of credited entries: 10
- Credit per entry: $100
- Total credited amount: $1,000

The Billing History displayed 10 separate `Survey completed` entries, each showing `Credited $100`, instead of issuing a single $100 reward.

**Screenshot:**

<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/afab7c91-9569-4d6c-aa5b-acfaeb6a42e4" />

<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/cb22b7bd-1d02-4c73-93d8-3c65a0c7c6fe" />

<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/11abe834-f76a-419e-b943-315abfacaebb" />

## Impact

1. Authenticated users can exploit concurrent survey submissions to generate duplicate account credits.
2. The vulnerability allows unauthorized accumulation of promotional or financial rewards.
3. Repeated exploitation could result in financial losses for the application owner.
4. The reward system's integrity and reliability may be compromised through duplicate credit allocation.

## Remediation

1. Enforce a server-side check to ensure each account can receive the survey reward only once.
2. Use atomic database transactions to process survey completion and reward allocation together.
3. Implement unique constraints or idempotency keys to prevent duplicate reward entries.
4. Apply concurrency-safe locking or equivalent controls during reward processing.
5. Validate the survey completion and reward eligibility on the server rather than relying solely on client-side submission controls.
