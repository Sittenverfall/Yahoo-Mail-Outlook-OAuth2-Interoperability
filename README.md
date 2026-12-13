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
