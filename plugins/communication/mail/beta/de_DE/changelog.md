# Änderungsprotokoll E-Mail

>**WICHTIG**
>
>Zur Erinnerung: Wenn keine Informationen zum Update vorhanden sind, bedeutet dies, dass es sich ausschließlich um eine Aktualisierung der Dokumentation, der Übersetzung oder des Textes handelt.

- E-Mail-Empfang (IMAP): Ein Gerät kann ein E-Mail-Postfach überwachen und bei jeder neuen E-Mail bestimmte Szenarien auslösen
    - Neuer Reiter „Eingang“: Server, Sicherheit (SSL/TLS, STARTTLS), überwachter Ordner, E-Mails als gelesen markieren
    - Filter nach Absender und Betreff
    - Neue Befehle „Info“: Eingangsdatum, Absender, Name des Absenders, Empfänger, Text, HTML, Anhänge und Betreff. Der Befehl „Betreff“ wird zuletzt aktualisiert, um als Auslöser zu dienen, auch bei zwei aufeinanderfolgenden E-Mails mit demselben Betreff
    - Optionale Speicherung von Anhängen mit automatischer Löschung nach einer konfigurierbaren Anzahl von Tagen
    - Sofortiger Empfang (IMAP IDLE) mit automatischer Wiederverbindung; E-Mails, die während eines Ausfalls von Jeedom eingegangen sind, werden beim Neustart verarbeitet
    - Neuer Empfangs-Daemon, der nur gestartet wird, wenn bei mindestens einem Gerät der Empfang aktiviert ist (keine zusätzlichen Abhängigkeiten)
- OAuth2-Authentifizierung für Google (Gmail, Google Workspace) und Microsoft (Microsoft 365, Outlook.com, Hotmail), sowohl beim Versenden (SMTP) als auch beim Empfangen (IMAP)
    - Neues Feld „Authentifizierung“ bei den Geräten, mit vorausgefüllten Servern
    - Anmeldung über das Gerät, automatische Verlängerung des Zugangs
    - OAuth2-Anwendungs-IDs, die in der Plugin-Konfiguration anzugeben sind
- Hinzufügen einer Konfigurationsseite für das Plugin und einer Schaltfläche „Konfiguration“ auf der Plugin-Seite
- IMAP-Passwörter und OAuth2-Zugänge werden in der Basis verschlüsselt
- Aktualisierung der Dokumentation
- Unterstützung benutzerdefinierter Gerätebilder (Jeedom 4.5)
- Wechsel in den Abhängigkeitsmodus

# 24/08/2024

- Aktualisierung der Dokumentation

# 15/01/2024

- Vorbereitung auf Jeedom 4.4
- Beste Unterstützung für PHP 8
- Aktualisierung der E-Mail-Verwaltungsbibliothek

# 18/03/2022

- Aktualisierung der Darstellung des Bildschirms zur Gerätekonfiguration

# 06/04/2021

- Möglichkeit, die Jeedom-Cloud-Dienste zum Versenden von E-Mails zu nutzen (in der Beta-Phase auf 5 E-Mails pro Tag begrenzt)

# 19/11/2020

- Neue Darstellung der Liste der Objekte
- Hinzufügen des Tags „V4-Kompatibilität“
- Aktualisierung des Plugin-Symbols

# 02/08/2019

- Unterstützung für PHP 7.3

# 30/03/2018

- Behebung des Problems mit dem fehlenden Symbol
