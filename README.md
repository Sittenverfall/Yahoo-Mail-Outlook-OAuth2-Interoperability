# Yahoo Mail / Outlook Classic OAuth2 interoperability

Independent public incident documentation — not an official Yahoo or Microsoft support repository.

**Status (2026-12-13): CLOSED — local recovery verified after KB5143899 and restart.**

Two previously working Yahoo Mail accounts could not be added to Microsoft Outlook Classic for Microsoft 365, version 2611, on Windows 11. Yahoo lists Microsoft Outlook as an authorized application, but Outlook displays a YahooImap sign-in error. App Password generation is unavailable in both affected accounts.

## Documentation
- [Incident #1: technical bug report](../../issues/1)
- [Technical evidence and diagnostic limits](docs/TECHNICAL_EVIDENCE.md)
- [Incident timeline and vendor contacts](docs/INCIDENT_TIMELINE.md)
- [Microsoft support transcript (2026-12-13, sanitized)](docs/MICROSOFT_SUPPORT_TRANSCRIPT_20261213.md)
- [Offline HTML transcript](docs/Microsoft_Support_Transcript_20261213.html)
- [Transcript provenance](docs/TRANSCRIPT_INTEGRITY.md)
- [Controlled diagnostic plan](docs/DIAGNOSTIC_PLAN.md)

## Objective
Restore reliable native Outlook Classic integration using a supported, secure authentication method. Request vendor transparency about changes to third-party access and a coordinated technical investigation. A permanent switch to webmail or another client is not the requested resolution.

## Contributing
Please use the existing issue for related reports. Include exact version/build, update channel, OS, dates, whether authorization is listed in Yahoo settings, availability of App Password generation, and reproducible results. Distinguish observed behavior from hypotheses. Never post account addresses, passwords, tokens, recovery details, or unredacted account screenshots.

The precise failing protocol stage and responsible vendor remain unconfirmed. The affected accounts are not evidence of a universal discontinuation of App Passwords.


## Microsoft documentation and scope clarification — 2026-12-13

Microsoft's [official Yahoo IMAP guidance](https://support.microsoft.com/en-us/support/known-issues/how-to-add-a-yahoo-imap-account-to-outlook-desktop-without-an-app-password) (updated August 11, 2023) states: “With OAuth support, no App Password is needed to add the Yahoo account to Outlook Desktop.” This contradicts the unconditional App Password requirement asserted during the support chat. The article describes rollout by update channel; the affected installation is now verified as Current Channel, build 20625.20206. The documentation does not establish the current failure's root cause.

The reporter confirms that their existing Gmail account currently works in Outlook Classic. Reports of Gmail failures elsewhere are not independently reproduced; existing synchronization is not a test of fresh account enrollment.


### Verified installation details — 2026-12-13
The reporter's Outlook Office Account screenshot confirms Microsoft 365 Outlook Classic version 2611, build 20625.20206, Click-to-Run, Current Channel, automatic updates enabled. The update channel and build are no longer unknown. The screenshot is not published because it contains the customer's subscription email address.


## Microsoft service incident OP1589375 and Yahoo retest — 2026-12-13

A reporter-supplied screenshot of the official @MSFT365Status [announcement](https://x.com/MSFT365Status/status/2131769635259256923) shows an initial report dated December 12, 2026, 16:14 (displayed local time), concerning sign-in errors in Microsoft 365 desktop clients, incident OP1589375. Subsequent posts report remediation, telemetry recovery, confirmation from affected users and eventual resolution. The screenshot does not explicitly identify Yahoo, Gmail, OAuth2 or the underlying cause. The full admin-center incident report has not been obtained. A causal connection to this Yahoo failure remains unverified. The initial public announcement preceded the December 13 support chat; the exported chat contains no reference to this incident.

On December 13 the reporter rechecked Yahoo account security and confirmed that App Password generation remains unavailable. A subsequent controlled test T05 confirmed successful enrollment after KB5143899 and restart. The missing App Password option is not proof that OAuth2 remains broken.


## Final resolution
Both Yahoo accounts now work via OAuth2 without app passwords, including sending, receiving and synchronization after Outlook restart, as confirmed by the reporter. Windows build 26300.10253. Root cause remains unproven; no further investigation planned. [Final issue](../../issues/1).
