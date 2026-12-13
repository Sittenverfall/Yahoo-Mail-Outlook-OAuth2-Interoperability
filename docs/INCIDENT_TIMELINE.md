# Incident timeline and escalation

| Date (Swiss local date) | Event | Status |
|---|---|---|
| 2026-12-10 | Last known working Outlook Classic connection, per reporter | Reported |
| 2026-12-12 | Both Yahoo accounts fail to integrate; App Password generator absent | Reported and documented via screenshots |
| 2026-12-12 | Standard local troubleshooting completed without resolution | Reported |
| 2026-12-12 | Yahoo Customer Care contacted privately on Reddit | Sent per reporter |
| 2026-12-12 | Public discussion submitted to r/yahoo | Moderator approval pending at last observation |
| 2026-12-12 | Technical report posted to r/Outlook and crossposted to r/MicrosoftOutlook | Visible in supplied profile screenshot |
| 2026-12-12 | Additional crossposting to Office/Microsoft 365 communities | Reported; final visibility not independently verified |
| 2026-12-12 | Yahoo UserVoice product feedback submitted | Processing notice observed; public visibility pending |
| 2026-12-12 | Microsoft support assistant exhausted; personal chat outside operating hours | No case number |
| 2026-12-12 | Public GitHub repository and incident #1 created | Confirmed by GitHub API |
| 2026-12-13 | Microsoft live support, 13:14–13:40 CET; support agent Gaurav ended chat after repeated escalation requests | [Sanitized transcript](MICROSOFT_SUPPORT_TRANSCRIPT_20261213.md) |
| 2026-12-13 | Negative support feedback and complaint submitted | Reported by customer |

## Vendor status
Yahoo: reporter states Yahoo referred the issue to Microsoft; formal complaint response not verified. Microsoft: live support completed without confirmed escalation or case number. No confirmed root cause or fix.

## Contact routes
- [Yahoo Help](https://help.yahoo.com/)
- [Yahoo Feedback](https://yahoo.uservoice.com/)
- [Microsoft Support](https://support.microsoft.com/contactus)
- [Reddit Outlook community](https://www.reddit.com/r/Outlook/)

Record subsequent vendor statements accurately, with dates and sanitized case references where appropriate. Do not publish private support correspondence or identifying account information without review.


## Microsoft documentation and scope clarification — 2026-12-13

Microsoft's [official Yahoo IMAP guidance](https://support.microsoft.com/en-us/support/known-issues/how-to-add-a-yahoo-imap-account-to-outlook-desktop-without-an-app-password) (updated August 11, 2023) states: “With OAuth support, no App Password is needed to add the Yahoo account to Outlook Desktop.” This contradicts the unconditional App Password requirement asserted during the support chat. The article describes rollout by update channel; the affected installation is now verified as Current Channel, build 20625.20206. The documentation does not establish the current failure's root cause.

The reporter confirms that their existing Gmail account currently works in Outlook Classic. Reports of Gmail failures elsewhere are not independently reproduced; existing synchronization is not a test of fresh account enrollment.


### Verified installation details — 2026-12-13
The reporter's Outlook Office Account screenshot confirms Microsoft 365 Outlook Classic version 2611, build 20625.20206, Click-to-Run, Current Channel, automatic updates enabled. The update channel and build are no longer unknown. The screenshot is not published because it contains the customer's subscription email address.
