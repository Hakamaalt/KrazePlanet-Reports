## Omise - Race Condition in Team Member Invitations

## Description

A Race Condition vulnerability was identified in the Team Member Invitation functionality of the application hosted at `condition.pwnedbox.site`. By submitting multiple concurrent invitation requests containing the same email address, an authenticated user can bypass the duplicate invitation restriction and cause multiple pending invitation records to be created for the same recipient.

## Steps to Reproduce

1. Log in to `https://condition.pwnedbox.site/` and navigate to **Team & Access**.
2. Click **Invite Member**, enter an email address, and select the required permission.
3. Intercept the `POST /team/memberships.php` request using Burp Suite.
4. Send the intercepted request to Burp Repeater.
5. Create multiple duplicate copies of the request using the same email address.
6. Configure the requests to execute concurrently using a parallel request group.
7. Send the requests simultaneously.
8. Refresh the Team Members page and observe the duplicate pending invitations.

## POC (Proof of Concept)

**Lab Address:** https://condition.pwnedbox.site/

**HTTP Method:** POST

**Affected Endpoint:** `/team/memberships.php`

**Request:**

```http
POST /team/memberships.php HTTP/2
Host: condition.pwnedbox.site
Cookie: PHPSESSID=<valid-session>
Content-Type: application/x-www-form-urlencoded

authenticity_token=<token>&email=<same-email>&membership%5Badmin%5D=0&membership%5Btechnical%5D=1&commit=<value>
```

**Testing Method:**

Multiple identical invitation requests containing the same email address were configured in Burp Suite Repeater and submitted concurrently using a parallel request group.

**Observed Result:**

The application processed multiple simultaneous invitation requests without correctly enforcing the duplicate invitation restriction.

- Multiple pending invitation records were created for the same email address.
- The Team Members page displayed 10 duplicate pending invitation entries.
- All duplicate invitations were assigned the Technical role.
- The application accepted concurrent requests instead of allowing only one pending invitation for the recipient.

**Screenshot:**

<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/3333fdde-c5a6-413f-8d20-53df2a7140e1" />

<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/79e62b63-5765-429d-bac7-d1e0c0e60e6b" />

<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/3d8e9840-41da-45d7-a89e-321f5d26a21f" />

## Impact

1. An authenticated user with invitation permissions could create multiple invitation records for the same recipient.
2. The recipient may receive repeated invitation emails, resulting in email spam or notification abuse.
3. Duplicate records can create inconsistencies in team membership and invitation management.
4. Repeated exploitation could increase administrative workload and consume application resources.

## Remediation

1. Enforce a database-level unique constraint for pending invitations using the account and normalized email address.
2. Perform duplicate checks and invitation creation within an atomic database transaction.
3. Implement concurrency-safe locking or equivalent controls to prevent simultaneous requests from creating duplicate records.
4. Introduce idempotency controls so repeated submissions of the same invitation request are processed only once.
5. Validate invitation eligibility on the server side before creating a new invitation record.
