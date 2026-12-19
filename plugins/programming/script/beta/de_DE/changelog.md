# Änderungsprotokoll-Skript

>**WICHTIG**
>
>Zur Erinnerung: Wenn keine Informationen zum Update vorhanden sind, bedeutet dies, dass es sich ausschließlich um eine Aktualisierung der Dokumentation, der Übersetzung oder des Textes handelt.

# 19/12/2026

- Behebung des Fehlers `content-hash` bei der Neuinstallation der Script-Abhängigkeiten. Falls Ihre HTML-Befehle nicht mehr funktionieren, starten Sie die Abhängigkeiten des Plugins nach dem Update neu, auch wenn deren Status „OK“ lautet.

# 11/12/2026

- Verwendung von `python3` für Python-Skripte ohne Shebang (korrigiert `python: not found` unter Debian 13)

# 28/05/2026

- Korrekturen an den Bedingungen der JSON-Befehle

# 15/04/2026

- Behebung des Fehlers bei der Anzeige der Optionen für den Typ „HTTP“ beim Erstellen eines Befehls, wenn zu diesem Zeitpunkt der Typ „Skript“ ausgewählt ist.
- Unterstützung der Shebang-Anweisung für Skriptbefehle
- Aktualisierung der Dokumentation

# 26/11/2025

- Unterstützung benutzerdefinierter Gerätebilder (Jeedom 4.5)

# 01/07/2024

- Fehlerbehebung
- Isolierung des Systems zur Aktualisierung der Geräte über Cron, um dessen Zuverlässigkeit zu gewährleisten

# 06/05/2024

- Interne Änderung zur Vermeidung unerwünschter Nebenwirkungen. Die Funktion „refresh“ der Klasse *script* wurde in „refreshAllInfo“ umbenannt, und die der Klasse *scriptCmd* wurde in „refreshInfo“ umbenannt. Falls Sie diese Methoden in Ihren Code-Block-Szenarien verwendet haben, müssen Sie diese anpassen.

# 11/01/2024

- Behebung eines Fehlers bei der Aktualisierung der Info-Befehle während einer Aktion

# 10/01/2024

- Behebung eines Fehlers bei HTTP-GET-Anfragen

# 08/01/2024

- Vorbereitung auf Jeedom 4.4
- Entfernung des integrierten Skript-Editors zugunsten des Editors aus dem Core
- Unterstützung von Tags in den URLs von Befehlen vom Typ XML, JSON und HTML, wie es bereits bei HTTP-Befehlen der Fall war
- Verbesserte Unterstützung für JSON in Aktionen vom Typ HTTP, JSON und XML (lesen Sie die Dokumentation sorgfältig durch, um zu erfahren, wie das funktioniert)

# 17/10/2022

- Aktualisierung der Befehlsliste für Jeedom v4.3

# 24/06/2020

- Korrektur der Benutzeroberfläche

# 14/05/2020

- Behebung eines Fehlers bei der Aktualisierung der Info-Befehle nach einer Aktion
- Verschiebung der Skripte aus dem Verzeichnis „core/resources“ in das Verzeichnis „data“ (wichtiges Update, das durchgeführt werden muss; wird es nicht durchgeführt, kann dies bei zukünftigen Updates des Kerns zum Verlust aller Skripte führen)

# 12/05/2020

- Möglichkeit, nach einer Aktion eine Verzögerung für die Aktualisierung von Informationsbefehlen hinzuzufügen

# 31/03/2020

- Fehlerbehebung

# 01/08/2019

- Unterstützung für PHP 7.3

# 05/06/2018

- Verbesserung der Sicherheit des Ressourcenverzeichnisses

# 25/05/2018

- Verbesserung der Benutzeroberfläche
- Hinzufügen einer Meldung, wenn das JSON ungültig oder nicht dekodierbar ist
- Hinzufügen eines Feldes zur Konfiguration von Select-Steuerelementen

# 25/04/2018

- Aktualisierung der Dokumentation
- Das Speichern des Skripts führt nicht mehr zum Schließen des Bearbeitungsfensters

# 30/03/2018

- Behebung des Problems mit dem fehlenden Symbol

# 13/03/2018

- Behebung von Fehlern bei der automatischen Aktualisierung der Befehle
