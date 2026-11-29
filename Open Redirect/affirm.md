## Open Redirect on Affirm

## Description
**Affected URL:** `https://affirm.pwnedbox.site/`

The application is vulnerable to an Open Redirect through improper URL path handling. By submitting a crafted path such as `//bing%2ecom`, the server responds with an HTTP 302 redirect to an external destination.

## Steps to Reproduce
1. Open `https://affirm.pwnedbox.site/`.
2. Capture the request using Burp Suite and send it to Intruder.
3. Test different redirect payload variations, including `//bing%2ecom`.
4. Observe the HTTP 302 response and inspect the `Location` header.
5. Open the crafted URL in a browser and verify that it redirects to Bing.

## POC (Proof of Concept)

**Lab Address:**
```text
https://affirm.pwnedbox.site/
```

**HTTP Method:** GET

**Vulnerable Component:** URL Path Handling

**Payload:**
```text
//bing%2ecom
```

**Crafted Request:**
```http
GET //bing%2ecom HTTP/2
Host: affirm.pwnedbox.site
```

**HTTP Response Evidence:**
```http
HTTP/2 302 Found
Location: //bing%2ecom
```

**Observed Result:**

The server responds with `HTTP/2 302 Found` and sets the `Location` header to `//bing%2ecom`. When accessed through a browser, the crafted path redirects the user to Bing, confirming the Open Redirect vulnerability.

**Screenshot:**

<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/7bb2ce19-dddb-455f-9b1f-771feb69c2b6" />

<img width="1718" height="915" alt="image" src="https://github.com/user-attachments/assets/9ed85d78-5b97-4cfc-9f1d-61d1b0593e48" />

<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/c1c9a882-6958-457c-9d4c-ff351dbd529a" />

<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/95b3cafd-7ccd-4e99-b656-747e58f8a8e9" />

## Impact
1. **Phishing Attacks:** Attackers can create deceptive links using the trusted application domain to redirect users to fraudulent websites.
2. **User Deception:** Users may trust the original application domain and fail to recognize the external destination.
3. **Malicious Website Redirection:** Users could be redirected to websites hosting malicious or deceptive content.
4. **Credential Theft Risk:** The redirect could be used to send users to fake login pages designed to collect credentials.

## Remediation
1. **Validate Redirect Destinations:** Allow redirects only to predefined and trusted destinations.
2. **Normalize URL Paths:** Decode and normalize URL paths before processing redirect requests.
3. **Block Protocol-Relative URLs:** Reject untrusted protocol-relative URLs such as `//example.com`.
4. **Restrict External Destinations:** Prevent arbitrary external hostnames from being used as redirect targets.
5. **Implement Safe Fallbacks:** Redirect users to a predefined internal page when the supplied destination fails validation.
