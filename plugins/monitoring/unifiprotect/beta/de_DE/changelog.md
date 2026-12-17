# Änderungsprotokoll Ubiquiti Unifi Protect

# Änderungsprotokoll Kamera

>**WICHTIG**
>
>Zur Erinnerung: Wenn keine Informationen zum Update vorhanden sind, bedeutet dies, dass es sich ausschließlich um eine Aktualisierung der Dokumentation, der Übersetzung oder des Textes handelt.

# 17/12/2026

- Für die Verbindung zu UniFi Protect wird nun ein API-Schlüssel verwendet. Geben Sie diesen ein, bevor Sie die Suche nach Geräten erneut starten.
- Bewegungen, Klingelzeichen und Erkennungen werden in Echtzeit empfangen. Nach einer Unterbrechung wird die Verbindung automatisch wiederhergestellt, ohne dass Daten nachgeladen werden müssen.
- Die Option „Live-Ereignisse deaktivieren“ wurde entfernt: Die Ereignisse werden über das offizielle Protect-Abonnement übertragen und sind weiterhin aktiv.
- Eine intelligente Bereichserkennung zeigt den erkannten Typ an (`person`, `vehicle`…) selbst wenn Protect die Meldung erst nach Beginn des Ereignisses übermittelt.
- Die Vorlagen, die verfügbaren Illustrationen und die Kennungen der kompatiblen Befehle bleiben erhalten.
- Bestehende Geräte werden nur dann migriert, wenn Sie die Gerätesuche selbst starten – niemals durch die tägliche automatische Synchronisierung. Überprüfen Sie Ihre Szenarien, bevor Sie den Vorgang starten. Die Befehle für Modus und Aufzeichnungsstatus, Punktestand, letzte Kommunikation und NVR-Telemetrie sind nicht mehr verfügbar.

# 16/12/2026

- Behebung des Verbindungsabbruchs bei Unifi Protect alle ~4 Stunden: Die Sitzung wird nun bei jedem Ablauf erneuert und nicht nur beim ersten Mal ([#16](https://github.com/jeedom/plugin-unifiprotect/issues/16))
- Sollte beim Abrufen der Informationen ein Fehler auftreten, wird der HTTP-Code im Protokoll angezeigt und bei der nächsten Aktualisierung wird eine neue Sitzung eröffnet.

# 24/08/2026

- Hinzufügen neuer Kameras

# 29/07/2026

- Es wurde die Möglichkeit hinzugefügt, den **Aufnahmemodus** bei den Kameras G4 und G5 zu ändern. Sofern von Ihrer Anlage unterstützt, sind folgende Einstellungen möglich: *Immer*, *Nie*, *Zeitplan*, *Erkennungen*, *Adaptiv*; Details finden Sie in der Ubiquiti-Dokumentation. Falls Sie andere kompatible Kameramodelle besitzen, geben Sie uns bitte Feedback.
- Behebung eines Fehlers beim Speichern eines Geräts
- Überblick über die Konfigurationsseite des Plugins

# 29/06/2026

- Unterstützung für UCG Max hinzugefügt
- Unterstützung für den G5 Turret Ultra hinzugefügt
- Korrektur: In der Konfiguration wurde der Standardport „443“ angezeigt, tatsächlich wurde jedoch der Port „8443“ verwendet. Bei Protect 7.1 muss der Port „443“ verwendet werden. Überprüfen Sie daher die Konfiguration des Plugins und legen Sie den Port „8443“ fest, falls Ihre Installation dies erfordert.
- Kleinere Korrekturen und Optimierungen
- Bewertungen von maschinellen Übersetzungen

# 28/09/2024

- Unterstützung für Unifi Protect 4.1 und 5.0

# 05/08/2024

- Unterstützung für UVC G4 Doorbell Pro PoE und UP Chime PoE hinzugefügt

# 15/01/2024

- Vorbereitung auf Jeedom 4.4

# 05/06/2023

- UDM PRO SE hinzufügen
- Erweiterung um UVC G5 Pro

# 26/04/2023

- Unterstützung für Unifios 2.3.10
- Website hinzufügen (für UDM PRO SE)

# 11/12/2021

- Unterstützung neuer Kameras
