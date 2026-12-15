# Änderungsprotokoll Edisio

>**WICHTIG**
>
>Zur Erinnerung: Wenn keine Informationen zum Update vorhanden sind, bedeutet dies, dass es sich ausschließlich um eine Aktualisierung der Dokumentation, der Übersetzung oder des Textes handelt.

# 14/12/2026

- Start des Daemons: kurze Pause (50 ms) zwischen dem Senden der Modul-IDs

# 11/12/2026

- Die Geräte werden nicht mehr jede Nacht gesichert, wenn sich ihr Batterietyp nicht geändert hat
- Plugin-Update: Geräte ohne bekanntes Modell werden ignoriert (keine PHP-Warnungen mehr)
- Anzeige eines Geräts: Zur Auflistung der Bilder wird nur der Ordner des jeweiligen Modells durchsucht
- Übermittlung an den Daemon: Fehler (Daemon gestoppt) werden nun in den Logs des Plugins angezeigt
- Dämon: Code-Bereinigung (ohne Funktionsänderung)
- Ein abgelehntes Modul (gesperrt oder unvollständig) unterbricht nicht mehr die Verarbeitung der anderen Module, die gleichzeitig empfangen wurden
- Korrektur der Darstellung von Geräten ohne ausgewähltes Bild und der Bilder im Fenster „Zustand“

# 21/03/2025

- Behebung eines Fehlers im Daemon (`AttributeError: 'dict' object has no attribute 'has_key'`)

# 02/02/2025

- Behebung eines Speicherlecks unter Debian 11
- Kompatibilität mit Debian 12
- Behebung kleinerer Fehler
- Mindestversion Jeedom 4.4
- Mindestversion Debian 11

# 06/08/2020

- Fehlerbehebung

# 10/01/2020

- Behebung eines Problems bei der Anzeige von Bildern und Modellen

# 11/09/2019

- Anpassung für Jeedom v4

# 13/08/2019

- Unterstützung für PHP 7.3

# 15/01/2018

- Behebung eines Fehlers 500 beim Übertragen des Wertes der Batterie

# 18/10/2018

- Behebung eines Fehlers, wenn die Protokollierungsstufe auf „Keine“ gesetzt ist
- Entfernung der doppelten Schaltflächen „Löschen“/„Speichern“
