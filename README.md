# Yahoo Mail / Outlook Classic OAuth2 interoperability

Independent public incident documentation — not an official Yahoo or Microsoft support repository.

**Status (2026-12-13): OPEN — no verified resolution.**

Two previously working Yahoo Mail accounts cannot be added to Microsoft Outlook Classic for Microsoft 365, version 2611, on Windows 11. Yahoo lists Microsoft Outlook as an authorized application, but Outlook displays a YahooImap sign-in error. App Password generation is unavailable in both affected accounts.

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
