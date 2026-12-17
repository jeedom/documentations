# Änderungsprotokoll Kamera

>**WICHTIG**
>
>Wenn keine Informationen zum Update vorhanden sind, bedeutet dies, dass es sich ausschließlich um eine Aktualisierung der Dokumentation, der Übersetzung oder des Textes handelt.

# 17/12/2026

- 37 UniFi Protect-Kameramodelle (G3 bis G6, AI-Serie) wurden mit Bild und Profil hinzugefügt, und die Namen der Profile „G3 Dome“ und „G4 Doorbell“ wurden korrigiert.

*Die folgenden Änderungen betreffen ausschließlich Geräte vom Typ ONVIF:*

- Korrekturen und Verbesserungen an der ponvif-Bibliothek.
- Verbesserung der Verbindungsverwaltung (`getOnvifClient`).
- Speichern der durch die Erkennung gemeldeten Dienst-URL, anstatt davon auszugehen `/onvif/device_service`.

# 12/12/2026

*Die folgenden Änderungen betreffen ausschließlich Geräte vom Typ ONVIF:*

- Korrekturen und Verbesserungen an der ponvif-Bibliothek.
- Hinzufügen einer Schaltfläche (`Analyse`), mit der die Konfiguration der Kamera abgerufen werden kann.
- Hinzufügen einer Schaltfläche (`Importer`), mit der sich Voreinstellungen (Presets) und die Ausgangsposition (Gotohome) abrufen sowie die entsprechenden Befehle automatisch erstellen lassen.

# 03/08/2026

- Korrekturen und kleinere Verbesserungen
- Erforderliche Mindestversion des Jeedom-Cores: 4.4

# 23/07/2026

- Hinzufügen einer Option zum Konvertieren von H265-Streams in H264
- Behebung eines Fehlers beim Zugriff auf Videoaufzeichnungen
- Verbesserung der Zeilenumbruchverarbeitung im Widget
- Hinzufügen der Reolink TrackMix-Kamera
- Hinzufügen der Ubiquiti G5 Turret Ultra-Kamera
- Korrektur der täglichen Reinigungsaufgabe *(Beendigung veralteter HLS-Streams und Rotation des lokalen Zugriffsschlüssels)*
- Erforderliche Mindestversion des Jeedom-Cores: 4.3.1

# 24/01/2024

- Verbesserung des Widgets

# 17/01/2024

- Fehlerbehebung beim Widget

# 16/01/2024

- Behebung eines Fehlers bezüglich der Größe des Widgets in den Designs

# 05/01/2024

- Behebung eines Fehlers bei der Anzeige der Kameras auf Mobilgeräten

# 03/01/2024

- Vorbereitung auf Jeedom 4.4

# 26/09/2023

- Unterstützung von ONVIF-PTZ-Befehlen

# 10/02/2022

- Behebung eines Problems mit einem nicht sichtbaren API-Schlüssel

# 31/01/2022

- Aktualisierung des API-Aufrufs

# 11/12/2021

- Unterstützung neuer Kameras
- Hinzufügen einer Schaltfläche zur Anzeige einer Kameravorschau auf der Konfigurationsseite

# 31/08/2021

- Änderung, um den Abruf aus einer Funktion eines anderen Plugins zu ermöglichen (wird für ein zukünftiges Unifi Protect-Plugin verwendet)
- Hinzufügen der Ubiquiti G4 Bullet-Kamera (Achtung: Auf der Kamera müssen anonyme Verbindungen aktiviert werden)

# 04/02/2021

- Behebung eines Problems, bei dem das Abrufen der Bilder nicht beendet wurde, obwohl keine Kameras mehr angezeigt wurden

# 29/11/2020

- Behebung eines Problems bei der Bildanzeige in den Designs

# 24/11/2020

- Neue Darstellung der Liste der Objekte
- Hinzufügen des Tags „V4-Kompatibilität“

# 30/08/2020

- Hinzufügen der Kamera Foscam FI9926P

# 07/07/2020

- Behebung eines Problems mit dem Standardport der Feed-URL für Foscam-Kameras – danke @nebz
- Hinzufügen der Reolink RLC-410-5MP-Kamera – danke @Dorsad
- RocketCam (Freebox) hinzugefügt – danke @JAG

# 26/06/2020

- Hinzufügen einer Dahua-Kamera
- Foscam-Kamera hinzufügen
- Deaktivierung der Bewegungserkennung
- Panasonic WC NP502 hinzugefügt – danke @Flobul
- IOS-Kamera hinzugefügt – danke @Flobul

# 16/06/2020

- Behebung des Problems beim Öffnen des Verlaufs im Feed-Modus

# 14/06/2020

- Verbesserung des Systems zur Bereinigung von Videostream-Dateien (Achtung: Die Funktion befindet sich noch in der Beta-Phase; es ist möglich, dass unsere Einstellung etwas zu aggressiv ist)
- Behebung eines Fehlers beim Abrufen der Bewegungsdaten der Foscam HD-Kameras
- Behebung eines Problems, das auftrat, wenn ein Benutzer ohne Administratorrechte den Videostream ansehen wollte
- Behebung eines Anzeigefehlers bei Designs im Modus „Nur Feed“
- Fehlerbehebung

# 11/0/2020

- Konfiguration hinzufügen
- Möglichkeit, das Kamerabild als Live-Video zu sehen (und nicht mehr Bild für Bild) – Beta
- Neugestaltung des Systems zur Vorkonfiguration der Kameras

# 11/05/2020

- Die ONVIF-Erkennungsfunktion ist wieder verfügbar (danke @Aidom)
- Möglichkeit, Befehle (im Skript-Format) zur Steuerung der Kameras zu verwenden

# 17/10/2019

- Optimierung der Bereinigungsfunktion für die Ordner der Kameras

# 10/10/2019

- Behebung eines Fehlers bei der Videoaufnahme unter Debian 10

# 25/09/2019

- Behebung eines Fehlers bei RTSP unter Debian 10

# 23/09/2019

- Fehlerbehebung
- Hinzufügen eines Feldes zur Einstellung von Video-Stream-Optionen (RTSP)

# 20/09/2019

- Fehlerbehebung

# 14/09/2019

- Behebung eines Fehlers, durch den der CronHourly-Task des Kamera-Plugins nicht abgeschlossen werden konnte
- Behebung eines Fehlers bei der Vorschau des Aufnahmeverlaufs

# 28/08/2019

- Verbesserung der RTSP-Unterstützung
- Fehlerbehebung

# 06/06/2019

- Behebung eines Problems, wenn die RTSP-Stream-URL „&“-Zeichen enthält
- Verbesserung der Sicherheit beim Videostream
- Behebung eines Problems, wenn die URL des Videostreams Leerzeichen enthält

# 21/01/2019

- Aktualisierung der Dokumentation
- Behebung eines Fehlers im Bedienfeld

# 17/01/2019

- Aktualisierung der Dokumentation
- Behebung eines Problems bei der Konfiguration von Wanscam q3(s)

# 15/01/2019

- Hinzufügen der Wanscam q3(s)-Kamera
- Automatische Modusauswahl basierend auf der Erfassungs-URL und dem Videostream (RTSP)
- Fehlerbehebung
- Ersetzung von #username# und #password# in Befehlen hinzugefügt
- Behebung eines Problems mit den Abhängigkeiten

# 01/06/2018

- Neugestaltung des Bedienfelds: Die Anzahl der Kameras pro Zeile wird nun in der Plugin-Konfiguration ausgewählt, ihre Größe wird automatisch berechnet
- Verbesserung des Widgets auf Mobilgeräten
- Unterstützung von RTSP/MJPEG-Videostreams... Achtung: Da eine Konvertierung stattfindet, sollte diese Funktion nur verwendet werden, wenn es keine andere Möglichkeit gibt. Bevorzugen Sie stattdessen Snapshots (schneller und weniger Belastung für Jeedom).

# 03/04/2018

- Aktualisierung der Dokumentation

# 10/03/2018

- Aktualisierung der Dokumentation
- Code-Optimierung

# 05/03/2018

- Fehlerbehebung

# 12/02/2018

- Fehlerbehebung
- Hinzufügen einer Option zum Deaktivieren jeglicher Bildkomprimierung auf der Jeedom-Seite
