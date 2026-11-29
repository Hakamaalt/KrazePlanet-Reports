## Open Redirect on HackerOne

## Description
The application is vulnerable to an Open Redirect caused by improper handling of URL paths. By supplying a crafted path containing double-encoded forward slashes and an external hostname, an attacker can trigger an HTTP 302 redirect to an external destination.

## Steps to Reproduce
1. Open the following crafted URL in a browser:

   `https://stranger.pwnedbox.site//%252f%252fbing%2ecom`
2. Submit the request to the application.
3. Observe the HTTP response returned by the server.
4. Verify that the response contains a `Location` header pointing to an external destination.

## POC (Proof of Concept)

**Affected URL:**
```text
https://stranger.pwnedbox.site/
```

**HTTP Method:** GET

**Vulnerable Component:** URL Path Handling

**Payload:**
```text
//%252f%252fbing%2ecom
```

**Crafted URL:**
```text
https://stranger.pwnedbox.site//%252f%252fbing%2ecom
```

**HTTP Response:**
```http
HTTP/2 302 Found
Location: ////bing.com
```

**Observed Result:**

The server returns an HTTP 302 response with the `Location` header set to `////bing.com`. This demonstrates that the crafted URL path causes the application to issue a redirect to an external destination.

**Screenshot:**

<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/6b76aac6-2c78-4e19-9daf-43a731f20312" />

<img width="1913" height="1019" alt="image" src="https://github.com/user-attachments/assets/c9957924-6f4e-4810-8480-0f312fdef31a" />

<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/25535688-4d73-4e3e-9421-ec2c88b3211b" />

## Impact
1. **Phishing Attacks:** Attackers can create deceptive links using the trusted application domain to redirect users to malicious websites.
2. **User Deception:** Users may trust the original domain and fail to recognize the external destination.
3. **Credential Theft:** The redirect could be used to send users to fake login pages designed to collect sensitive credentials.
4. **Malicious Content Distribution:** Users could be redirected to websites hosting malicious or deceptive content.

## Remediation
1. **Validate Redirect Destinations:** Allow redirects only to explicitly trusted destinations.
2. **Normalize URL Paths:** Decode and normalize URL paths before processing them to prevent encoded slash manipulation.
3. **Reject External Hostnames:** Prevent user-controlled path values from being interpreted as external redirect destinations.
4. **Use Safe Redirects:** Prefer predefined internal paths instead of constructing redirect locations from untrusted input.
5. **Implement a Safe Fallback:** Redirect users to a default internal page whenever the supplied destination fails validation.
