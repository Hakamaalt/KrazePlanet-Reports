## Title
2FA Disabled External User Can Participate in a 2FA-Enabled Program's Report

## Description
**Affected URL:** https://participate.pwnedbox.site/

The application does not consistently enforce the program's 2FA requirement when accepting collaboration invitations. A user whose account has 2FA disabled can accept an invitation to collaborate on a report associated with a program that requires 2FA, and is successfully added as a collaborator.

## Steps to Reproduce
1. Log in as Alice Carter, whose account has 2FA enabled.
2. Open a program that requires 2FA for report submission.
3. Create a report and add Mallory Reed as a collaborator.
4. Log in as Mallory Reed, whose account has 2FA disabled.
5. Open the collaboration invitation and click **Accept**.
6. Verify that Mallory appears as an accepted collaborator on the report.

## POC (Proof of Concept)

**Lab Address:** https://participate.pwnedbox.site/

**Test Accounts:**
- Alice Carter — 2FA enabled
- Mallory Reed — 2FA disabled

**Observed Result:**
- Alice creates a report under a program requiring 2FA and invites Mallory as a collaborator.
- Mallory successfully accepts the invitation despite having 2FA disabled.
- The report details show Mallory as an accepted collaborator.

**Screenshot:**

<img width="1451" height="772" alt="image" src="https://github.com/user-attachments/assets/8e84315b-5c0c-4e04-8573-1d171bca276d" />

<img width="1408" height="752" alt="image" src="https://github.com/user-attachments/assets/f208200b-ce3c-44d0-a2b7-15a796bb39e1" />

<img width="1442" height="773" alt="image" src="https://github.com/user-attachments/assets/a872f67e-da00-40e1-b122-8bef41e75668" />

## Impact
An account without the required 2FA protection can participate in reports associated with a 2FA-enforced program.

- Bypasses the intended 2FA eligibility requirement for collaborators.
- Allows accounts with weaker authentication protection to access shared report information.
- May expose sensitive vulnerability details and collaboration-related bounty information.

## Remediation
1. Enforce the program's 2FA requirement for every collaborator, not just the primary report submitter.
2. Check the invited user's 2FA status on the server before accepting the invitation.
3. Reject invitation acceptance when the account does not meet the program's security requirements.
4. Revalidate collaborator eligibility when accessing or participating in the report.
