# Controlled diagnostic plan

No further live authentication tests were performed by the repository authoring assistant. The following are proposed steps, not completed tests.

1. Record full Outlook version/build, update channel and Windows build from the installed product.
2. Avoid repeated sign-in attempts while account-level restrictions may be active. A 24-hour quiet period is a conservative diagnostic precaution, not a verified Yahoo policy for this specific error.
3. Request a Microsoft support case and supported diagnostic collection instructions before further invasive local changes.
4. If the vendor recommends a retest, perform one controlled attempt, record local time and exact UI outcome, and stop if security restrictions recur.
5. Ask the vendors to determine whether the authorization callback completed, token exchange succeeded, and the IMAP server accepted authentication. Do not publish raw tokens, passwords, authorization codes or sensitive logs.
6. If needed, compare with another supported OAuth2 client or Outlook build in an isolated environment. Such a comparison is diagnostic only; switching clients is not the requested permanent resolution.

## Acceptance criteria
- Both affected Yahoo accounts can be added to Outlook Classic reliably via a supported authentication path.
- Sending and receiving email work after Outlook restart and subsequent token renewal, without repeated interactive sign-in or weakening account security.
- The vendor documents a reproducible supported solution or corrective change.

## Open questions
- Full Outlook build and update channel.
- Precise OAuth2/IMAP failing stage and vendor-side diagnostic results.
- Whether App Password eligibility changed, and why.
- Whether temporary restrictions are contributing to the observed failures.
- Whether other versions/accounts are affected.
