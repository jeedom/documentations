# UniFi Protect-Plugin

Jeedom verbindet sich über seine Schnittstelle direkt mit der UniFi Protect-Konsole [Offizielle Integrations-API](https://developer.ui.com/protect). Das Plugin erkennt den NVR, die Kameras und die Türklingeln. Es empfängt die Ereignisse der Kameras über WebSocket und aktualisiert den Status der Geräte über HTTPS.

## Update von der alten Version

Der im Plugin gespeicherte Benutzername und das Passwort werden bei der Aktualisierung gelöscht. Bereiten Sie einen API-Schlüssel vor und überprüfen Sie die Szenarien, die die entfernten Befehle verwenden, bevor Sie die Suche nach Geräten starten. Vorhandene Geräte werden nur durch diese manuell gestartete Suche migriert: Die tägliche automatische Synchronisierung erstellt neue Geräte, ändert jedoch keine Geräte aus der alten Version.

Bei der Erkennung nutzt Jeedom die vorhandenen Geräte weiter und behält die Befehlskennungen der kompatiblen Befehle bei. Die folgenden Befehle sind in der offiziellen API, die mit Protect 7.4.119 überprüft wurde, nicht mehr verfügbar und werden aus den Profilen entfernt.

- **Kameras** – Aufnahmestatus, Wiedergabe und Änderung des Aufnahmemodus, Zeitstempel des letzten Ereignisses und der letzten Kommunikation mit Protect.
- **Glockenspiele** — letzte Kommunikation mit Protect.
- **NVR** – Betriebsdauer, letzte Kommunikation, SSH-Status, Fehlercode sowie Prozessor-, Speicher- und Speicherkapazitätswerte.

Die benutzerspezifische Einstellung der Benachrichtigungen ist nicht mehr verfügbar.

## Konfiguration

1. Öffnen Sie in der UniFi-Konsole je nach Version **Protect → Integrationen** oder **Einstellungen → Control Plane → Integrationen**. Erstellen Sie einen API-Schlüssel mit Zugriff auf Protect und kopieren Sie ihn.
2. Geben Sie in den Plugin-Einstellungen die lokale IP-Adresse oder den Hostnamen der Konsole, den HTTPS-Port (standardmäßig 443) und den API-Schlüssel ein.
3. Speichern Sie die Änderungen, klicken Sie auf **UniFi Protect-Geräte suchen** und starten Sie anschließend den Plugin-Daemon neu. Spätere Änderungen an der Adresse oder dem API-Schlüssel werden vom Daemon ohne Neustart berücksichtigt.
4. Passen Sie bei Bedarf die **Aktualisierungsrate** der Statusmeldungen an (Standardwert: 3 Sekunden). Der Ereignisstrom ist unabhängig von diesem Intervall.

## Verfügbare Informationen

- **NVR** – API-Zugänglichkeit und Protect-Version.
- **Kameras und Türklingeln** — Verbindungsstatus. Das Modell und die MAC-Adresse werden angezeigt, sofern sie von der Konsole bereitgestellt werden.
- **Kamera-Plugin** — Wenn dieses Plugin installiert ist, werden die Kameras automatisch angelegt und die JPEG-Schnappschüsse sind über Jeedom zugänglich.

## Live-Veranstaltungen

Der Daemon empfängt neue Ereignisse, deren Datum, die letzte Bewegung und den letzten Alarmton. Bei einer intelligenten Zonenerkennung übernimmt der Befehl **Ereignis** den zuerst erkannten Typ, zum Beispiel `person` oder `vehicle`. Die Klingelsteuerung wird standardmäßig bei erkannten Türklingelmodellen angezeigt.

Die WebSocket-Verbindung ist lokal. Nach einer Unterbrechung stellt der Daemon die Verbindung automatisch wieder her. Ereignisse, die während der Unterbrechung aufgetreten sind, werden nicht nachgeliefert. Bei einer manuellen Aktualisierung werden lediglich die Zustände aktualisiert.
