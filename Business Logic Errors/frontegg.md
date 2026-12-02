## Bypassing the block of Security Domain Restriction using Unicode character “ä”

## Description

**Affected URL:** https://frontegg.pwnedbox.site/index.php?action=invite

The application implements an organization-level email domain restriction intended to prevent invitations to restricted domains such as `yopmail.com`. However, the invitation validation can be circumvented using a visually similar Unicode domain.

By replacing the standard `a` character in the domain with the German character `ä` (U+00E4), an attacker can submit an address such as `admin1234@yopmäil.com`. The application accepts the modified address and displays a successful invitation message despite blocking the original `yopmail.com` address.

## Steps to Reproduce

1. Log in and navigate to the Invite Users page.
2. Submit an email address using the restricted domain `yopmail.com`.
3. Observe that the application blocks the invitation.
4. Replace the standard `a` in the domain with the Unicode character `ä`.
5. Submit `admin1234@yopmäil.com`.
6. Observe that the application accepts the invitation.

## POC (Proof of Concept)

**Lab Address:** https://frontegg.pwnedbox.site/

**Affected Functionality:** User invitation and organization email domain restriction.

**Restricted Domain:**
```text
yopmail.com
```

**Original Email:**
```text
admin@yopmail.com
```

**Modified Email:**
```text
admin1234@yopmäil.com
```

**Unicode Character:** `ä` (U+00E4 — Latin small letter a with diaeresis)

**Observed Result:**
- The original email address using `yopmail.com` is blocked by the organization policy.
- The modified email address using `yopmäil.com` is accepted.
- The application displays: `Invite sent to admin1234@yopmäil.com`.
- The domain restriction does not prevent this visually similar Unicode domain from being invited.

**Screenshot:**

<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/88f62481-e30e-42a1-b6a0-69449d1268dc" />

<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/cb51c645-b83e-493a-881b-fc75ba23f158" />

## Impact

An attacker with permission to invite users may circumvent the intended domain restriction by submitting visually similar Unicode domains.

- Invitations can be sent to domains that visually resemble restricted domains.
- Organizational email-domain policies may be bypassed for lookalike domains.
- Users may be misled by visually similar email addresses.
- Potential unauthorized onboarding if the invited accounts can subsequently access the organization.

## Remediation

1. Normalize and validate email addresses consistently on the server before applying domain policies.
2. Convert internationalized domain names to their canonical IDNA representation before comparison.
3. Enforce an explicit allowlist or denylist of permitted canonical domains.
4. If internationalized domains are not required, reject non-ASCII characters in email domains.
5. Consider Unicode confusable-character detection for domains that resemble restricted domains.
6. Apply the same validation during invitation creation and account activation.
