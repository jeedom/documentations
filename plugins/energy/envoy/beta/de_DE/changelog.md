# Änderungsprotokoll Enphase Envoy

- Korrektur der Energieverbrauchsdaten des aktuellen Tages und der letzten sieben Tage, wenn das Gateway inkonsistente Summenwerte zurückgibt, insbesondere bei der Firmware-Version D8.3.
- Korrektur des Nettoverbrauchs über sieben Tage sowie der Berechnung der Ein- und Ausgänge zwischen zwei Erfassungszeitpunkten.
- Wiederherstellung der lokalen Sitzung vor der Erneuerung des Enphase-Tokens und Löschen der Authentifizierungsdaten aus den Debug-Protokollen.
- Aktualisierung der Konfiguration und der Dokumentation für die Gateways der Version 7 und höher.
- Unterstützung benutzerdefinierter Gerätebilder (Jeedom 4.5)
- Verwaltung des Anmelde-Cookies für Gateways, die dies erfordern.

# 25/08/2024

- Aktualisierung der Dokumentation
- Verbesserung der Token-Erneuerung

# 08/01/2024

- Vorbereitung auf Jeedom 4.4

# 12/07/2023

- Verbesserte Fehlerbehandlung mit der Firmware v7
- Einführung eines automatischen Token-Wiederherstellungssystems für Firmware der Version 7

# 07/07/2023

- Kompatibilität mit Firmware-Version V7 hinzugefügt

>**WICHTIG**
  > Sie müssen die Synchronisierung über die Plugin-Seite neu starten, sonst treten Fehler auf und nichts funktioniert.

# 05/05/2020

- Änderung des Timeouts auf 10 Sekunden

# 26/04/2020

- Erstversion
