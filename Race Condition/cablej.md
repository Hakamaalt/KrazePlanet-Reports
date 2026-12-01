## Urban Dictionary - Race Condition in Definition Votes

## Description

A Race Condition vulnerability was identified in the definition voting functionality of the application hosted at `cablej.pwnedbox.site`. By submitting multiple identical upvote requests concurrently to the `/vote.php` endpoint, an authenticated user can bypass the intended one-vote restriction and increase the vote count multiple times for the same definition.

## Steps to Reproduce

1. Log in to `https://cablej.pwnedbox.site/` and open any definition.
2. Click the **Like (Upvote)** button and intercept the request using Burp Suite.
3. Send the intercepted `POST /vote.php` request to Burp Repeater.
4. Create multiple duplicate copies of the request.
5. Configure the requests to execute concurrently using a parallel request group.
6. Send the requests simultaneously.
7. Refresh the definition page and compare the updated upvote count.

## POC (Proof of Concept)

**Lab Address:** https://cablej.pwnedbox.site/

**HTTP Method:** POST

**Affected Endpoint:** `/vote.php`

**Affected Parameters:**
- `defid`: `1`
- `direction`: `up`

**Request:**

```http
POST /vote.php HTTP/2
Host: cablej.pwnedbox.site
Cookie: PHPSESSID=<valid-session>
Content-Type: multipart/form-data; boundary=<boundary>

--<boundary>
Content-Disposition: form-data; name="defid"

1
--<boundary>
Content-Disposition: form-data; name="direction"

up
--<boundary>--
```

**Testing Method:**

Multiple identical upvote requests targeting the same definition were configured in Burp Suite Repeater and submitted concurrently using a parallel request group.

**Observed Result:**

The application processed multiple concurrent upvote requests from the same authenticated user, resulting in repeated vote increments.

- Initial upvote count: `1853`
- Final upvote count: `1867`
- Total increase: `14` votes
- Server response: `success: true`
- User vote: `"up"`

The results demonstrate that concurrent requests can bypass the intended voting restriction and artificially increase the vote count for a single definition.

**Screenshot:**

<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/608e4b22-5158-4e35-a3df-1f612d578d8a" />

<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/53fdd7d3-2013-4c70-96de-8897930b270b" />

## Impact

1. An authenticated user could manipulate definition voting statistics by generating multiple votes through concurrent requests.
2. Definition popularity can be artificially increased or decreased, affecting its visibility and ranking.
3. Vote-based recommendations and community feedback may become unreliable.
4. Repeated exploitation could undermine the integrity of the application's voting system.

## Remediation

1. Enforce a unique database constraint on the combination of user ID and definition ID to ensure one vote per user for each definition.
2. Perform vote validation and vote-count updates within an atomic database transaction.
3. Use appropriate database locking to prevent simultaneous requests from bypassing existing voting restrictions.
4. Ensure that repeated requests from the same user update an existing vote rather than creating additional vote increments.
5. Implement concurrency-safe server-side validation before updating voting statistics.
