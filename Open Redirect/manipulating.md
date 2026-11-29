## Open Redirect Vulnerability in OAuth Flow Leading to Potential Phishing Attack

## Description
**Affected URL:** `https://manipulating.pwnedbox.site/`

The application's OAuth authorization flow accepts an external destination through the `redirect_uri` parameter without enforcing proper destination validation. By modifying this parameter, an attacker can cause users to be redirected to an external website after authorizing the application.

## Steps to Reproduce
1. Open `https://manipulating.pwnedbox.site/`.
2. Click **Sign in with Lichess**.
3. Modify the OAuth authorization URL by setting `redirect_uri=https://bing.com`.
4. Observe that the Lichess authorization page displays Bing as the intended redirect destination.
5. Click **Authorize**.
6. Verify that the browser redirects to Bing with OAuth `code` and `state` parameters in the URL.

## POC (Proof of Concept)

**Lab Address:**
```text
https://manipulating.pwnedbox.site/
```

**HTTP Method:** GET

**Affected Parameter:** `redirect_uri`

**Payload:**
```text
https://bing.com
```

**Crafted URL:**
```text
https://manipulating.pwnedbox.site/oauth/authorize?client_id=lichess4545&redirect_uri=https://bing.com
```

**Observed Result:**

The OAuth authorization page accepts the external destination `https://bing.com` and displays it under the message "You will be redirected to". After clicking **Authorize**, the browser navigates to Bing with OAuth authorization parameters (`code` and `state`) in the URL. This confirms that the OAuth flow permits redirection to an external destination.

**Screenshot:**

<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/25d9ad24-09eb-4515-b677-a32c1bf31fb8" />

<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/836405dc-da49-4e32-94b6-40641a926d74" />

<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/b3c4cfb2-653d-4e3b-a513-7ebbcd3459d9" />

<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/7bf0be6e-b79a-47f4-b0ce-ddc262294f35" />

## Impact
1. **Phishing Attacks:** Attackers can use the trusted application domain to initiate OAuth flows that redirect users to fraudulent websites.
2. **User Deception:** Users may trust the authorization flow and overlook the fact that the final destination is an external domain.
3. **Authorization Code Exposure Risk:** OAuth authorization codes may be exposed to an external destination. Their potential misuse depends on additional protections such as PKCE and client validation.
4. **Social Engineering:** The vulnerability can make malicious links appear more legitimate by using the trusted application's OAuth authorization flow.

## Remediation
1. **Strict Redirect URI Validation:** Accept only exact, pre-registered callback URLs associated with the OAuth client.
2. **Reject Arbitrary Destinations:** Block unregistered external domains, wildcard matches, and untrusted redirect URIs.
3. **Validate Before Authorization:** Verify the complete `redirect_uri` before displaying the consent page or issuing an authorization code.
4. **Implement PKCE:** Require PKCE to protect authorization codes against interception and unauthorized redemption.
5. **Secure Authorization Responses:** Ensure authorization codes are delivered only to validated callback URLs and that OAuth state values are properly validated.
