# Technical evidence

Date of report: 2026-12-12. Evidence below is a privacy-preserving transcription and description of reporter-supplied screenshots and troubleshooting statements. It is not a network trace or an independently reproduced authentication test. Original account screenshots are not published.

| ID | Evidence | Interpretation |
|---|---|---|
| E01 | Outlook UI: `Wir konnten Sie leider nicht bei "YahooImap" anmelden. Versuchen Sie es bitte später noch mal.` | Account setup failed; no protocol-level error code is visible. |
| E02 | Yahoo Security UI shows two-step verification enabled, authenticator app, Windows passkey, recovery email options and Microsoft Outlook listed under third-party sign-in with email access. No App Password generator is visible in the supplied security overview. | Authorization is registered; token delivery or successful IMAP authentication is not proven. |
| E03 | Reporter confirms generator absent on two accounts, previously working on December 10. | Account-specific observed limitation; global policy not established. |
| E04 | Microsoft support search displays suggestions to generate a Yahoo App Password. | The displayed suggested workaround is unavailable to these affected accounts. Search suggestions are not themselves proof of official current product policy. |
| E05 | Microsoft support assistant suggests deleting Yahoo OAuth credentials and registry identities. Reporter confirms both already attempted without success. | Documented standard remediation has not resolved the incident. |
| E06 | Microsoft support contact screen shows chat unavailable and weekend opening hours 10:00–18:00 (UTC+01:00). | A personal support case was not opened on December 12. |

## Completed troubleshooting (reporter statement)
- Fresh Outlook profiles; Yahoo-related Office and Edge registry entries removed.
- Windows Credential Manager: Yahoo OAuth2 entries removed, including entries containing `tp_yahoo_imap_Oauth2`.
- Browser cookies and authentication data cleared.
- Authenticator-based two-factor authentication, recovery email verification and Windows passkey established.
- Third-party permissions renewed; manual setup attempted.

## Failure hypotheses (not confirmed)
OAuth2 callback, authorization code exchange, token issuance/validation, IMAP XOAUTH2 acceptance, account restrictions, or client-side regression. No raw logs establish which stage failed. Do not interpret an authorized-app entry as proof of a successful token exchange. Reporter notes possible 12–24 hour temporary restrictions after repeated attempts; exact trigger and duration for this incident remain unverified.
