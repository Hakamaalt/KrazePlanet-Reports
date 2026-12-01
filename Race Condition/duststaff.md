## Dust - Race Condition in Folder Creation (Folder Limit Bypass)

## Description

A Race Condition vulnerability was identified in the folder creation functionality of the application hosted at `duststaff.pwnedbox.site`. By submitting multiple folder creation requests concurrently to `/api/folders.php`, an authenticated user can bypass the configured folder limit, allowing more folders to be created than permitted.

## Steps to Reproduce

1. Log in to `https://duststaff.pwnedbox.site/` and navigate to **Knowledge → Folders**.
2. Observe the initial folder count, which is `9/10`.
3. Intercept a folder creation request using Burp Suite.
4. Send the intercepted request to Burp Repeater.
5. Create multiple copies of the same request.
6. Configure the requests to execute concurrently using a parallel request group.
7. Send the requests simultaneously.
8. Refresh the folder list and observe that the total folder count exceeds the configured limit.

## POC (Proof of Concept)

**Lab Address:** https://duststaff.pwnedbox.site/

**HTTP Method:** POST

**Affected Endpoint:** `/api/folders.php`

**Request:**

```http
POST /api/folders.php HTTP/1.1
Host: duststaff.pwnedbox.site
Content-Type: application/json
Cookie: PHPSESSID=<valid-session>

{
  "name": "Downloads",
  "description": "",
  "space_id": 9
}
```

**Testing Method:**

Multiple identical folder creation requests were configured in Burp Suite Repeater and submitted simultaneously using a parallel request group to trigger concurrent processing.

**Observed Result:**

The application processed multiple folder creation requests concurrently without correctly enforcing the configured folder limit.

- Initial folder count: `9/10`
- Final folder count: `19`
- Multiple folders named `Downloads` were successfully created.
- The configured folder limit was exceeded.

This demonstrates that concurrent requests can bypass the folder limit validation and create additional folders beyond the permitted maximum.

**Screenshot:**

<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/63400bfe-88ce-4417-ac7f-411f0c037f81" />

<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/d9490007-b566-47b8-bfe7-91cf93a13183" />

## Impact

1. An authenticated user could create more folders than the configured account limit allows.
2. The vulnerability enables bypassing application-level resource restrictions.
3. Excessive folder creation could consume additional database and storage resources.
4. Repeated exploitation could increase resource usage and potentially affect application performance.

## Remediation

1. Enforce folder limits through server-side validation rather than relying on application-level checks alone.
2. Perform folder-count validation and folder creation within a single atomic database transaction.
3. Use appropriate row-level or account-level locking to prevent simultaneous requests from bypassing the limit.
4. Implement database constraints or equivalent concurrency-safe controls where applicable.
5. Recheck the configured folder limit immediately before inserting a new folder and reject requests once the limit is reached.
