<h1>Create Users Manually in Okta </h1>
Manually created user accounts directly within the Okta environment. Created two new users,
configured their basic profile information, to become familiar with the user creation process
commonly used by IAM administrators when onboarding new employees or contractors.<br />
<h2>Environments and Technologies Used</h2>
- Okta
<h2>Operating Systems Used </h2>
- Windows 11
<h2>Created the two users Amy Adams and Renee Hayes manually.</h2>
<p>
<img width="752" height="77" alt="Screenshot 2026-06-25 165905" src="https://github.com/user-attachments/assets/7390915f-9c51-432e-8fac-78f6bdfb35df" 
>


---

## Security objective and validation plan

**Okta manual provisioning.** The lab presents an IAM administrative workflow relevant to secure access and identity operations.

### Existing evidence

The original README describes: Two user accounts manually created. The public rendered README contains 1 image element(s). Preserve original evidence after redaction; this addendum does not claim an additional verified result.

### Enhancement

Add approval, duplicates, activation and deactivation tests.

### Proposed reproduction and validation

1. Obtain approval for an isolated lab and disposable test accounts.
2. Create an approved synthetic user; check identity state, then deactivate it.
3. Capture pre-change and post-change state and correlate available audit events with the lab test.
4. Test an unapproved or unsupported case and record whether access is denied or routed for review.
5. Remove only temporary lab-created access/resources after approval; document cleanup.

| Control | Expected | Actual |
|---|---|---|
| Authorized test | Approved scope only | Not run |
| Negative test | Unapproved access not granted | Not run |
| Evidence | Relevant change and outcome traceable | Not run |
| Cleanup | Temporary lab access removed | Not run |

Keep screenshots free of personal identifiers, IPs, tenant IDs, phone numbers, credentials, authentication details and system secrets. Use least privilege. Record real outcomes, not illustrative expected results.
