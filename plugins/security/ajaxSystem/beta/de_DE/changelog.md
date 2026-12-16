# Änderungsprotokoll von Ajax Systems

>**WICHTIG**
>
>Zur Erinnerung: Wenn keine Informationen zum Update vorhanden sind, bedeutet dies, dass es sich ausschließlich um eine Aktualisierung der Dokumentation, der Übersetzung oder des Textes handelt.

# 16/12/2026

- Entfernung des Befehls „Nachtmodus“ aus den Gruppen: Ajax unterstützt keinen Nachtmodus auf Gruppenebene (er gilt für die gesamte Zentrale), daher schlug dieser Befehl systematisch fehl. Verwenden Sie stattdessen den Befehl „Nachtmodus“ des Hubs. Denken Sie daran, Ihre Szenarien zu aktualisieren, in denen dieser Befehl verwendet wurde ([#58](https://github.com/jeedom/plugin-ajaxSystem/issues/58))

# 10/12/2026

- Unterstützung der Zwei-Faktor-Authentifizierung (2FA) für Ajax-Konten bei der Anmeldung
- Das Ajax-Passwort wird nicht mehr im Klartext übertragen (SHA-256-Hash, wie von der Ajax-API vorgeschrieben)
- Meldung im Nachrichtencenter, wenn die Ajax-Sitzung abläuft (7 Tage ohne Zwei-Faktor-Authentifizierung, 1 Jahr mit)
- Korrektur des angezeigten Zustands der Batterie des Hubs, der nach einer Aktualisierung bei 1 % lag
- Verbesserte Verwaltung von Gruppen in Multi-Hub-Systemen
- Korrektur der Echtzeit-Aktualisierungen von Gruppen und deren Migration bei Installationen mit mehreren Hubs
- Die Synchronisierung läuft trotz eines nicht lesbaren Geräts oder Hubs weiter, und die ungültige Antwort wird im Protokoll vermerkt
- Die Synchronisierung läuft im Hintergrund und wartet 60 Sekunden, wenn die Jeedom-Cloud die Anzahl der Anfragen begrenzt, anstatt fehlzuschlagen
- Korrektur der Erneuerung von Ajax-Sitzungen bei gleichzeitigen Anfragen und nach einer Ablehnung des Sitzungstokens
- Bessere Diagnose von Verbindungsfehlern, ohne dass die Tokens in den Protokollen angezeigt werden

# 15/04/2026

- Steuerung von Doppelgeräten (z. B. Doppelschalter)

# 12/01/2026

- Fehlerbehebung
- Verbesserung der Synchronisation der Geräte

# 25/11/2025

- Fire Protect 2 hinzugefügt
- Fire Protect 2 plus hinzugefügt

# 02/07/2025

- Hinzufügen des Superior Hub Hybrid (4G)

# 17/06/2025

- Einbau des Waterstops
- Bessere Verwaltung von Cloud-Anfragen
- Hinzufügen von Ereigniscodes zur Fernbedienung (Space Control)
- FireProtect2PlusSb hinzugefügt
- Hinzufügen von KeypadTouchscreen

# 07/09/2024

- Minimalversion des Core 4.4
- Behebung eines Fehlers bei bestimmten Gerätekonfigurationen

# 01/09/2024

- Bessere Reinigung der SIA-Steuerungen
- Verbesserte Ereignisverwaltung (Alarmereignisse werden nun an den Hub weitergeleitet)

# 10/08/2024

- Behebung eines Problems mit dem Ajax-Anmeldefenster, das manchmal unterhalb des Konfigurationsfensters des Plugins angezeigt wurde

# 07/08/2024

- Bessere Ereignisverwaltung (wenn die Quelle der Benutzer und nicht der Hub ist)
- Entfernung des SIA-Teils (zu kompliziert in der Wartung und funktioniert nur sehr selten)
- Unterstützung für das MotionCamPhod-Modul hinzugefügt

# 06/01/2024

- Behebung eines Problems bei der Installation der Abhängigkeiten

# 03/01/2024

- Vorbereitung auf Jeedom 4.4
- Verbesserung der Verwaltung des SIA
- Fehlerbehebung

# 06/06/2023

- Fibra-Hub hinzufügen

# 23/08/2022

- Gruppenverwaltung hinzugefügt
- Verbesserung der Unterstützung für Multi-Transmitter

# 09/06/2022

- Deaktivierung der stündlichen automatischen Aktualisierung der Informationen, um die Anzahl der Ajax-Aufrufe zu begrenzen und eine Überschreitung des Kontingents zu verhindern

# 21/02/2021

- Behebung eines Fehlers im SIA-Protokoll

# 05/01/2021

- Behebung eines Problems mit Socket

# 04/01/2022

- Optimierung der Installation von Abhängigkeiten
- Korrektur der Farbverwaltung der Geräte
- Hinzufügen des Dual Curtain Outdoor
- Wall Switch hinzufügen

# 11/12/2021

- Farbmanagement der Module zur korrekten Bildanzeige (erfordert eine erneute Synchronisierung)
- Behebung eines Problems mit den externen Eingängen des DoorProtect (das Löschen der Geräte und eine Neusynchronisierung sind erforderlich)
- Behebung eines Problems mit dem SIA-Daemon
- Aktualisierung der Dokumentation

# 02/12/2021

- Hinzufügen von Ein-/Aus-Befehlen für die Relais
- Hinzufügen eines SIA-Daemons zum lokalen Abruf bestimmter Informationen (bitte lesen Sie die Dokumentation zur Konfiguration sorgfältig durch)
- Hinzufügen kompatibler Geräte

# 19/08/2021

- Zufällige Verschiebung des Cron-Jobs für die Aktualisierung, um das Problem „You have exceeded the limit in 100 requests per minute“ zu beheben

