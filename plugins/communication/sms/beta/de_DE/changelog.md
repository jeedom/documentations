# SMS-Änderungsprotokoll

>**WICHTIG**
>
>Zur Erinnerung: Wenn keine Informationen zum Update vorhanden sind, bedeutet dies, dass es sich ausschließlich um eine Aktualisierung der Dokumentation, der Übersetzung oder des Textes handelt.

## 11/12/2026

- Die PIN und der API-Schlüssel werden beim Start des Daemons nicht mehr in den Protokollen angezeigt
- Korrektur der Aufteilung von SMS-Nachrichten mit Akzentzeichen (UTF-8)
- Unterstützung von Emojis und Sonderzeichen in gesendeten SMS
- Bestätigungsmeldungen werden nicht mehr angefordert (behebt einen Fehler bei bestimmten Modems, z. B. SIM7600)
- Ein ungültiger Wert bei **Maximale Zeichenanzahl pro SMS** verhindert den Versand nicht mehr (es wird 140 verwendet)
- Der Daemon liest die Signalstärke des Modems nur noch einmal pro Zyklus aus.
- Modems ohne internen Speicher (`ME`): der Fehler `CMS 321` wird beim Start nicht mehr als Fehler angezeigt
- **Sicherheit**: Zulässige Nummern werden nun exakt abgeglichen (bisher konnten Interaktionen auch bei Nummern genutzt werden, die einen Teil einer zulässigen Nummer enthielten). Nummern im internationalen Format (`+33…`), mit `00`, mit Leerzeichen oder im nationalen Format (`06…`, `0470…`) sind nach wie vor anerkannt
- SMS von nicht-digitalen Absendern (Mobilfunkanbieter, Dienste) können niemals eine Interaktion auslösen; wenn **Nachrichten von unbekannten Nummern zulassen** aktiviert ist, werden sie nun an die Befehle **Nachricht** und **Absender** weitergeleitet
- **Sicherheit**: Die Startparameter des Daemons werden überprüft und mit Escape-Zeichen versehen; der Port des Modems ist nicht mehr für alle Benutzer offen (`chmod 777`)
- Leerzeichen und Trennzeichen, die in der PIN und im SMS-Gateway (SMSC) eingegeben werden, werden ignoriert

## 08/09/2024

- Fehlerbehebung beim Empfang von SMS

## 31/08/2024

- Kompatibilität mit Debian 12
- Erforderliche Mindestversion von Jeedom: 4.4.8

# 10/01/2024

- Es wurde ein neuer Befehl **Nachricht senden an** hinzugefügt, mit dem Sie eine SMS an eine benutzerdefinierte Nummer senden können, ohne den Kontaktbefehl erstellen zu müssen. So können Sie beispielsweise eine SMS an eine Nummer senden, die Sie über einen Info-Befehl eines anderen Geräts unter Jeedom erhalten haben. Bitte beachten Sie, dass keine Überprüfung der Nummer erfolgt; die Nummern müssen im internationalen Format angegeben werden.
- Deaktivierung der Flusssteuerung bei der Verbindung zum Modem, um Probleme mit bestimmten Modems (z. B. Lixee-Modems) zu vermeiden
- Zwei neue Optionen wurden hinzugefügt: **Nachrichten von unbekannten Nummern zulassen** & **Unbekannte Nummern automatisch hinzufügen**; siehe Dokumentation.
- Behebung eines Problems, bei dem bestimmte GSM-Schlüssel beim Start des Daemons falsche Zeichen zurückgaben.

# 18/10/2022

- Aktualisierung der Befehlsliste für Jeedom v4.3

# 20/07/2022

- Migration des Daemons auf Python 3

# 17/11/2020

- Allgemeine Optimierungen
- Neue Darstellung der Liste der Objekte
- Hinzufügen des Tags „V4-Kompatibilität“

# 25/09/2019

- Umstellung auf die Jeedom-Schnittstelle v4

# 11/08/2019

- Unterstützung für PHP 7.3

# 18/10/2018

- Verbesserung der Überprüfung der Absendernummer
- Behebung eines Fehlers, wenn die Protokollierungsstufe auf „Keine“ gesetzt ist

# 26/04/2018

- Aktualisierung der Dokumentation

# 25/04/2018

- Korrektur des Links in der Dokumentation
