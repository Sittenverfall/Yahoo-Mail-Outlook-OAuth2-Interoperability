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


## Microsoft service incident OP1589375 and Yahoo retest — 2026-12-13

A reporter-supplied screenshot of the official @MSFT365Status [announcement](https://x.com/MSFT365Status/status/2131769635259256923) shows an initial report dated December 12, 2026, 16:14 (displayed local time), concerning sign-in errors in Microsoft 365 desktop clients, incident OP1589375. Subsequent posts report remediation, telemetry recovery, confirmation from affected users and eventual resolution. The screenshot does not explicitly identify Yahoo, Gmail, OAuth2 or the underlying cause. The full admin-center incident report has not been obtained. A causal connection to this Yahoo failure remains unverified. The initial public announcement preceded the December 13 support chat; the exported chat contains no reference to this incident.

On December 13 the reporter rechecked Yahoo account security and confirmed that App Password generation remains unavailable. A fresh Outlook enrollment test after the reported Microsoft remediation has not yet been documented. The missing App Password option is not proof that OAuth2 remains broken.


## Community evidence — 2026-12-13

Two follow-up reports in the reporter's r/Outlook discussion (reviewed via supplied screenshots; not independently reproduced):

- **u/Wrong_Property639:** Windows 11 26H2, OS build 26300.10251; Outlook Microsoft 365 MSO 64-bit, version 2611 build 16.0.20625.20206, matching the reporter's Outlook build. Failure began on December 12 in the morning. A Yahoo email prompt led to a Turbify web access login loop. Removing generic credentials, clearing Office Identity/Identities registry entries and creating another Outlook profile did not resolve it immediately. Outlook worked again that evening without further intervention reported. KB5143579 had been installed early that morning; a laptop with the same Outlook configuration reportedly worked and had not received that update. The affected account type, exact error, current KB installation status and recovery mechanism remain to be confirmed.
- **u/bpsmicro:** Gmail, not Yahoo. Reports authentication issues shortly after installing KB5143579. Uninstalling the update alone did not resolve the problem in that environment. Earlier report describes uninstalling the KB, clearing `%localappdata%/Microsoft/OneAuth` and `%localappdata%/Microsoft/IdentityCache`, rebooting and successfully reauthenticating Gmail. Other users reportedly recovered after uninstall alone. Applicability to Yahoo remains untested by this commenter.

These are community observations, not controlled experiments. The temporal association with KB5143579 warrants investigation, but neither a common root cause nor a causal link to OP1589375 is established. The Turbify login loop is not yet confirmed to be the same YahooImap failure. The original Yahoo case remains unresolved. No recommendation to remove security updates is made.


## Local system correlation — 2026-12-13

Reporter-supplied PowerShell output confirms KB5143579 is installed as a Security Update, InstalledOn 2026-12-12, and Windows 11 version 26H2, build 26300.10251 (CurrentBuild 26300, UBR 10251). Together with the previously documented Outlook version 2611 build 20625.20206, these values match the affected system reported by u/Wrong_Property639. The displayed midnight value does not establish the actual installation time. Exact event-log timing and the other user's current KB status remain pending. This strengthens the rationale to investigate the update but does not establish causation. No update removal has been performed in this check.


### Exact update installation event — 2026-12-13
Reporter-supplied Windows System event log output: Microsoft-Windows-WindowsUpdateClient, event ID 19, TimeCreated 2026-12-12 07:15:09 (local system time), successful installation of 2026-12 Security Update KB5143579 (26300.10251). The exact first local authentication failure time remains unknown; causality is not established.


### First observed local failure window — 2026-12-13
The reporter recalls first observing the YahooImap failure on 2026-12-12 between approximately 16:00 and 17:58 Swiss local time, after the logged KB5143579 installation at 07:15:09. This is a retrospective estimate, not a log-confirmed onset time. The first observation window overlaps the public OP1589375 announcement at 16:14. Neither the actual onset nor a causal relationship is established.


### Refined troubleshooting chronology — 2026-12-13
The reporter further recalls beginning AI-assisted troubleshooting on December 12 between approximately 16:00 and 17:00 Swiss local time. The failure had therefore been observed by the start of that troubleshooting. This refines the earlier retrospective observation window; the original AI conversation timestamps have not been inspected. Actual onset and causality remain unknown.


## T05 — Successful recovery after KB5143899 — 2026-12-13

Reporter-supplied Windows event ID 19 records KB5135566 (26300.10248) installed 2026-12-09 12:38:36 and KB5143579 (26300.10251) installed 2026-12-12 07:15:09. Windows Update screenshots show KB5143899 offered before installation. The reporter reproduced the same failure before installing KB5143899, closed Outlook, saved work, installed the update, restarted, and confirmed Windows 26H2 CurrentBuild 26300 UBR 10253. Yahoo account enrollment in Outlook Classic and mail synchronization then succeeded. Result: PASS for reported enrollment and synchronization. Account count, outbound mail, persistence after another restart, and unchanged security settings have not yet been explicitly confirmed. The test supports a recovery association with the update/restart, not proof of root cause or a documented OAuth fix. Server-side changes remain possible. No security update removal was required. Keep issue open pending validation.
