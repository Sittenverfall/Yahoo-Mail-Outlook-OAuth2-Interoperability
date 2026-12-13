# Microsoft Support transcript — 2026-12-13

All 25 exported entries, in chronological order (CET). Gaurav is the display name in the export. Original English text is included where available. Internal identifiers are omitted from this reading copy. System events are explicitly shown. No claim is made that the export contains all server-side events.

## 13:14:31 — System

Ein Agent kümmert sich gleich um Sie.

System tags: `system,agentassignmentready,displaytocustomer`

## 13:14:33 — System

Durchschnittliche Wartezeit: 4 Minuten

System tags: `system,averagewaittime,customeraveragewaittimeinminutes,displaytocustomer`

## 13:14:47 — System

Gaurav ist zur Unterhaltung hinzugestoßen.

System tags: `system,agentaccepted,displaytocustomer`

## 13:14:53 — Gaurav

Vielen Dank, dass Sie den Microsoft Support kontaktiert haben. Ich bin Gaurav. Wie kann ich Ihnen heute behilflich sein? 

Bitte bleiben Sie in diesem Chat aktiv und antworten Sie innerhalb von 2-3 Minuten, um eine Trennung zu vermeiden.

**Original English:**

Thank you for contacting Microsoft Support. I'm Gaurav. How may I assist you today?

Please stay active on this chat and respond within 2-3 minutes to avoid disconnection.

## 13:15:21 — Customer

hallo  eine sekunde bitte

## 13:15:57 — Customer

Guten Tag Gaurav

Seit dem 12.12.2026 können zwei zuvor einwandfrei funktionierende Yahoo-Mail-Konten nicht mehr in Outlook Classic (Microsoft 365, Version 2611, Windows 11) eingebunden werden.

Die OAuth2-Autorisierung bei Yahoo erfolgt, und Outlook wird bei Yahoo als autorisierte Anwendung angezeigt. Trotzdem erscheint in Outlook folgende Fehlermeldung:

«Wir konnten Sie leider nicht bei "YahooImap" anmelden. Versuchen Sie es bitte später noch mal.»

Folgende Massnahmen wurden bereits erfolglos durchgeführt:

- Erstellung neuer Outlook-Profile
- Bereinigung der Windows-Anmeldeinformationen
- Bereinigung relevanter Registry-Einträge
- Widerruf und erneute Erteilung der OAuth2-Autorisierung
- Manuelle Kontoeinrichtung
- Überprüfung und Änderung der Yahoo-Sicherheitseinstellungen

Auch die Generierung von App-Passwörtern ist bei beiden Yahoo-Konten nicht verfügbar.

Der Sachverhalt und die bisherigen Untersuchungsergebnisse sind öffentlich dokumentiert:

https://github.com/Sittenverfall/Yahoo-Mail-Outlook-OAuth2-Interoperability

Yahoo wurde ebenfalls bereits offiziell kontaktiert.

Ich bitte um eine weiterführende technische Untersuchung, gegebenenfalls eine Eskalation an das zuständige Outlook-Entwicklungsteam sowie die Vergabe einer offiziellen Supportfallnummer.

Vielen Dank.

## 13:19:26 — Gaurav

Danke, dass Sie uns das Problem gemeldet haben. Wir werden es sofort angehen.

**Original English:**

Thank you for reporting the problem to us. We will address it immediately.

## 13:20:02 — Gaurav

Wäre es in Ordnung, wenn ich mich vorübergehend über Microsofts Fernhilfe-Tool mit deinem Computer verbinde, um das Problem zu untersuchen? 

 

Wir werden das Quick Assist Tool verwenden, ein gesicherter Fernkanal, der von Microsoft genutzt wird. So können wir Ihren Computer zur Fehlerbehebung anzeigen und steuern. 

 

Der Fernassistenzsupport von Microsoft ermöglicht es einem Microsoft-Supportprofi an einem anderen Ort, Ihren Computerbildschirm zu sehen und über eine gesicherte Verbindung an Ihrem Computer zu arbeiten. Während ich mit Ihrem Gerät verbunden sein werde, können Sie auch Tastatur und Maus steuern. Ich werde meine Arbeit erledigen und sobald meine Arbeit erledigt ist, bin ich sofort aus Ihrem System raus.

**Original English:**

Would it be alright if I remotely connect to your computer temporarily via Microsoft's remote assistance tool to look into the issue?

 

We will use Quick Assist tool which is a secured remote channel used by Microsoft. This will allow us to view and control your computer for troubleshooting.

 

Remote Assistance Support from Microsoft allows a Microsoft support professional in another location to view your computer screen and work on your computer over a secured connection. While I will be connected to your device, you will also be able to control the keyboard and mouse. I will do my work and once my work is done then I will be out of your system then and there.

## 13:23:38 — Customer

geht es nicht ohne.. wenn ich auf den rechner lasse sehen sie meine ganzen passwörter. geben sie mir doch eine anleitung: ich IT versiert genug

Damit wir bereits durchgeführte Massnahmen nicht wiederholen, hier eine Zusammenfassung unserer bisherigen Untersuchungen:

- Neue Outlook-Profile erstellt.
- Beide Yahoo-Konten separat getestet.
- Windows-Anmeldeinformationsverwaltung bereinigt.
- Relevante Outlook- und Office-Registry-Einträge bereinigt.
- Browser-Cache, Cookies und Sitzungsdaten gelöscht.
- Microsoft-Outlook-Autorisierung bei Yahoo widerrufen und erneut erteilt.
- Automatische und manuelle IMAP-Kontoeinrichtung getestet.
- Zwei-Faktor-Authentifizierung bei Yahoo aktiviert und getestet.
- Microsoft Authenticator eingerichtet.
- Passkeys eingerichtet und getestet.
- Wiederherstellungs-E-Mail-Adressen hinterlegt.
- Verfügbarkeit von Yahoo-App-Passwörtern geprüft. Die Generierungsfunktion steht bei beiden Konten nicht zur Verfügung.

Die OAuth2-Autorisierung wird bei Yahoo erfolgreich durchgeführt. Microsoft Outlook erscheint anschliessend als autorisierte Anwendung in der Yahoo-Kontoverwaltung. Trotzdem schlägt die Kontoeinrichtung in Outlook Classic fehl.

Sämtliche Massnahmen blieben hinsichtlich Outlook Classic erfolglos.

Ich verfüge über langjährige Berufserfahrung im IT System Engineering und kann technische Diagnosemassnahmen selbstständig durchführen.

Bitte teilen Sie mir mit, welche weiterführenden Diagnosemöglichkeiten, Logging-Funktionen oder OAuth2-Tracing-Verfahren für Outlook Classic zur Verfügung stehen.

## 13:25:07 — Gaurav

Nun, wir brauchen das App-Passwort zur Synchronisierung, bitte überprüfen Sie die Yahoo-Website inkognito und prüfen, ob Sie die Option haben, ein App-Passwort zu erstellen.

**Original English:**

Well, we need the app password to synchronize, please check the yahoo website in incognito and check if it gives you option to create app password.

## 13:26:51 — Customer

Yahoo bietet bei beiden betroffenen Konten keine Generierung von App-Passwörtern mehr an. Genau darauf habe ich bereits in meiner ursprünglichen Problembeschreibung hingewiesen.

Outlook Classic unterstützt zudem die moderne OAuth2-Authentifizierung für Yahoo-Konten, weshalb hierfür grundsätzlich kein App-Passwort erforderlich sein sollte.

Das eigentliche Problem besteht darin, dass die Autorisierung bei Yahoo erfolgreich erfolgt, Outlook jedoch anschliessend die Kontoeinrichtung nicht abschliessen kann.

Bitte eskalieren Sie den Fall an einen Techniker mit entsprechenden Kenntnissen der OAuth2-Implementierung in Outlook Classic.

## 13:27:28 — Gaurav

Da das erforderliche App-Passwort nicht generiert werden kann, müssen Sie das Support-Team Ihres E-Mail-Dienstleisters kontaktieren, um weitere Unterstützung bei der Suche nach dem App-Passwort zu erhalten. Der Authentifizierungsprozess kann ohne die erforderlichen Zugangsdaten nicht abgeschlossen werden.

**Original English:**

Since the required app password cannot be generated, you must contact your email service provider's support team for further assistance to het the app password. The authentication process cannot be completed without the necessary credentials.

## 13:27:41 — Gaurav

Darf ich wissen, ob es noch andere Probleme gibt, bei denen ich dir außer diesem helfen kann?

**Original English:**

May I know if there are any other issues I can help you with apart from this?

## 13:28:52 — Customer

Ja, Sie gehen leider nicht auf meine eigentliche technische Fragestellung ein.

Seit wann benötigt Outlook Classic für eine OAuth2-Authentifizierung zwingend ein App-Passwort?

Beide Yahoo-Konten funktionierten bis vor wenigen Tagen ohne App-Passwort. Yahoo erteilt Outlook weiterhin die OAuth2-Autorisierung.

Yahoo wurde, wie bereits mitgeteilt, ebenfalls kontaktiert.

Bitte beantworten Sie daher folgende Fragen:

1. Unterstützt Outlook Classic Version 2611 weiterhin die OAuth2-Authentifizierung für Yahoo-Mail?
2. Warum soll zusätzlich zur OAuth2-Autorisierung ein App-Passwort erforderlich sein?
3. Auf welche offizielle technische Microsoft-Dokumentation stützen Sie diese Aussage?

Ich bitte erneut um eine Eskalation an den Second-Level-Support sowie um Mitteilung der offiziellen Supportfallnummer.

Eine pauschale Verweisung an Yahoo ohne technische Untersuchung seitens Microsoft stellt keine ausreichende Fehleranalyse dar.

## 13:31:34 — Customer

Ergänzend möchte ich darauf hinweisen, dass Yahoo mich ausdrücklich an Microsoft verwiesen hat, da Yahoo die Ursache in der OAuth2-Implementierung von Outlook Classic sieht.

Microsoft verweist mich nun wiederum an Yahoo.

Dieses gegenseitige Verweisen auf den jeweils anderen Anbieter ist nicht zielführend und löst das technische Problem nicht.

Ich erwarte daher eine qualifizierte technische Untersuchung seitens Microsoft und gegebenenfalls eine direkte Koordination zwischen den zuständigen technischen Abteilungen beider Unternehmen.

Bitte eskalieren Sie den Supportfall entsprechend und teilen Sie mir die Fallnummer mit.

## 13:32:46 — Gaurav

Da Yahoo für die Verwaltung seiner Authentifizierungsinfrastruktur, der OAuth2-Autorisierungsdienste und der Kontosicherheitsrichtlinien verantwortlich ist, empfehlen wir, den Yahoo-Support für weitere Untersuchungen zu kontaktieren. 

Yahoo Support ist am besten geeignet, um zu überprüfen, ob kontospezifische Einschränkungen oder Änderungen im Authentifizierungsdienst zu diesem Problem beitragen.

**Original English:**

Since Yahoo is responsible for managing its authentication infrastructure, OAuth2 authorization services, and account security policies, we recommend contacting Yahoo Support for further investigation.

Yahoo Support is best positioned to verify whether any account-specific restrictions or authentication service changes are contributing to this issue.

## 13:33:06 — Gaurav

Das App-Passwort ist kein Microsoft-Problem.

**Original English:**

The app password is not a Microsoft issue.

## 13:33:30 — Gaurav

Um die erforderliche Authentifizierung abzuschließen, sind die Zugangsdaten erforderlich.

**Original English:**

To complete the necessary authentication the credentials are required.

## 13:34:54 — Customer

Haben sie meinen Text gelesen?? Sie gehen nicht auf meine Fragen ein.

Wir drehen uns im Kreis.

Dass Yahoo für seine Authentifizierungsinfrastruktur verantwortlich ist, steht ausser Frage. Microsoft ist jedoch für die clientseitige OAuth2-Implementierung in Outlook Classic verantwortlich.

Ob die Fehlerursache aufseiten von Yahoo oder Microsoft liegt, muss technisch untersucht werden. Eine solche Untersuchung haben Sie bisher nicht durchgeführt.

Sie haben zudem keine meiner konkreten technischen Fragen beantwortet und keine Dokumentation vorgelegt, welche Ihre Behauptung zur zwingenden Notwendigkeit eines App-Passworts bei OAuth2 stützt.

Ich bitte Sie daher ausdrücklich:

- Verbinden Sie mich mit Ihrem Vorgesetzten oder einem qualifizierten Second-Level-Techniker.
- Teilen Sie mir die offizielle Supportfallnummer mit.
- Dokumentieren Sie meine Eskalationsanforderung im Supportfall.

Ich möchte keine weitere Wiederholung derselben Standardantwort erhalten.

## 13:37:30 — Gaurav

Entschuldigung, aber von unserer Seite aus lässt sich nichts tun, da Sie das notwendige App-Passwort nicht haben.

**Original English:**

Apologies but there is nothing can be done from our end as you do not have the necessary app password.

## 13:38:27 — Customer

Ihre Ausführungen scheinen auf einem nicht mehr aktuellen technischen Kenntnisstand zu beruhen.

Yahoo hat die Generierung von App-Passwörtern bei meinen beiden Konten deaktiviert. Nach bisherigen Recherchen gibt es zudem Hinweise darauf, dass weitere Yahoo-Nutzer von dieser Einschränkung betroffen sind.

Genau deshalb ist die Unterstützung moderner Authentifizierungsverfahren wie OAuth2 durch Outlook Classic von entscheidender Bedeutung.

OAuth2 verwendet Zugriffstoken und benötigt bei ordnungsgemässer Implementierung kein zusätzliches App-Passwort.

Wenn Microsoft weiterhin auf App-Passwörter verweist, obwohl diese beim E-Mail-Anbieter nicht mehr verfügbar sind, stellt dies keine nachhaltige technische Lösung dar.

Ich fordere Sie daher erneut auf, mich mit Ihrem Vorgesetzten oder dem Second-Level-Support zu verbinden.

Sollten Sie eine Eskalation verweigern, bitte ich Sie, dies ausdrücklich zu bestätigen, zu begründen und mir die Supportfallnummer mitzuteilen.

Der bisherige Gesprächsverlauf wird für die weitere Beschwerde dokumentiert.

## 13:40:09 — Gaurav

Wie gesagt, ohne das Passwort lässt sich nichts tun. 
Sobald Sie die erforderlichen Details erhalten, kontaktieren Sie uns bitte zurück. 
Bitte kontaktieren Sie den Yahoo-Support.

**Original English:**

As I said without the password there is nothing can be done.
Once you get the required details, please contact us back.
Please contact the yahoo support.

## 13:40:09 — Gaurav

Vielen Dank, dass Sie während unseres Gesprächs so bescheiden und verständnisvoll waren. Ihre Geduld und Freundlichkeit haben es zu einer Freude gemacht, Ihnen zu helfen.

**Original English:**

Thank you so much for being so humble and understanding throughout our conversation. Your patience and kindness have made it a pleasure to assist you.

## 13:40:18 — Gaurav

Dein Feedback ist uns wichtig. Bitte bleiben Sie in diesem Chatfenster, um uns von Ihrer Erfahrung zu berichten. 

Für Ihre zukünftige Referenz besuchen Sie bitte unsere Selbsthilfe-Websites, z. B. https://www.support.microsoft.com oder Microsoft Q&A | Microsoft Learn . 

 

Vielen Dank, dass Sie den Microsoft Support kontaktiert haben. 

 

Du hast mit Gaurav gesprochen. Es war mir eine Freude, dir heute zu helfen. Hab einen schönen Tag, bleib sicher, bleib gesund.

**Original English:**

Your feedback is important to us. Please stay in this chat window to tell us about your experience.

For your future reference, please visit our self-help websites i.e. https://www.support.microsoft.com or Microsoft Q&A | Microsoft Learn .

 

Thank you for contacting Microsoft Support.

 

You were interacting with Gaurav. It's been pleasure assisting you today. Have a great day, stay safe stay healthy.

## 13:40:20 — System

Gaurav hat die Unterhaltung beendet.

System tags: `system,agentendconversation,displaytocustomer`

