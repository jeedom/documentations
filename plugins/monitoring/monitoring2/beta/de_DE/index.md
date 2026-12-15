# Plugin-Überwachung

Das Plugin ermöglicht die Überwachung von Systemen und verfügt über mehrere Schnittstellen: CLI (Bash), SNMP, Ping und URL

> **WICHTIG**
>
> Dieses Plugin ist recht komplex und erfordert daher, dass man die Dokumentation sorgfältig liest und über gewisse Vorkenntnisse verfügt. ES IST KEIN PLUG-AND-PLAY-PLUGIN

# Konfiguration

Nachdem Sie das Plugin heruntergeladen haben, müssen Sie es lediglich aktivieren.

# Ausstattung

Die Konfiguration der Monitoring-Geräte ist über das Menü „Plugins“ und anschließend „Monitoring“ zugänglich.

- Name des Geräts
- Übergeordnetes Objekt
- Kategorie
- Aktivieren
- Sichtbar
- Aktualisierungshäufigkeit: im Cron-Format (z. B. \*/15 \* \* \* \*)
- Motor: Motor, der für das betreffende Gerät aktiviert werden muss.
- Bash-/Shell-Einstellungen
		- Modus: lokal oder ferngesteuert (bei „lokal“ muss nichts weiter ausgefüllt werden)
		- IP
		- Benutzername
		- Passwort
- SNMP-Einstellungen
		- IP
		- Protokoll
		- Benutzername
		- Passwort
		- Authentifizierungsmodus
		- Sicherheit
		- Priv-Protokoll
		- Passphrase für den privaten Bereich
- Ping-Einstellungen
		- IP

# Motor

SNMP
----

Die SNMP-Engine ermöglicht es, eine Verbindung zu SNMP-Geräten herzustellen und Werte abzurufen. Nachfolgend finden Sie Beispiele für SNMP-OIDs.

### Allgemeine OIDs

#### Laden

| OID | Daten |
|--------------------------------------|--------------------------------------|
| .1.3.6.1.4.1.2021.10.1.3.1 | Ladezeit: 1 Minute |
| .1.3.6.1.4.1.2021.10.1.3.2 | 5-Minuten-Last |
| .1.3.6.1.4.1.2021.10.1.3.3 | 15-Minuten-Last |

#### CPU

| OID | Daten |
|--------------------------------------|--------------------------------------|
| .1.3.6.1.4.1.2021.11.9.0 | Anteil an der Benutzer-CPU-Zeit |
| .1.3.6.1.4.1.2021.11.50.0 | Brutto-CPU-Zeit des Benutzers |
| .1.3.6.1.4.1.2021.11.10.0 | Anteile an der System-CPU-Zeit |
| .1.3.6.1.4.1.2021.11.52.0 | Roh-CPU-Zeit des Systems |
| .1.3.6.1.4.1.2021.11.11.0 | Anteile der CPU-Leerlaufzeit |
| .1.3.6.1.4.1.2021.11.53.0 | Rohdaten zur CPU-Leerlaufzeit |
| .1.3.6.1.4.1.2021.11.51.0 | Raw Nice CPU-Zeit |

#### Speicherstatistiken

| OID | Daten |
|--------------------------------------|--------------------------------------|
| .1.3.6.1.4.1.2021.4.3.0 | Gesamt-Swap-Größe |
| .1.3.6.1.4.1.2021.4.4.0 | Verfügbarer Auslagerungsspeicher |
| .1.3.6.1.4.1.2021.4.5.0 | Gesamter RAM-Speicher des Geräts |
| .1.3.6.1.4.1.2021.4.6.0 | Gesamtmenge an freiem RAM |
| .1.3.6.1.4.1.2021.4.11.0 | Gesamt-RAM-Auslastung |
| .1.3.6.1.4.1.2021.4.13.0 | Gesamt-RAM (gemeinsam genutzt) |
| .1.3.6.1.4.1.2021.4.14.0 | Gesamt-RAM-Puffer |
| .1.3.6.1.4.1.2021.4.15.0 | Gesamt-Cache-Speicher |

#### Disk

| OID | Daten |
|--------------------------------------|--------------------------------------|
| .1.3.6.1.4.1.2021.9.1.2.X | Pfad, unter dem das Laufwerk eingebunden ist |
| .1.3.6.1.4.1.2021.9.1.3.X | Pfad des Geräts für die Partition |
| .1.3.6.1.4.1.2021.9.1.6.X | Gesamtgröße der Festplatte/Partition (kByte) |
| .1.3.6.1.4.1.2021.9.1.7.X | Freier Speicherplatz auf der Festplatte |
| .1.3.6.1.4.1.2021.9.1.8.X | Belegter Speicherplatz auf der Festplatte |
| .1.3.6.1.4.1.2021.9.1.9.X | Prozentsatz des belegten Speicherplatzes auf der Festplatte     |
| .1.3.6.1.4.1.2021.9.1.10.X | Prozentsatz der belegten Inodes auf der Festplatte    |

#### System

| OID | Daten |
|--------------------------------------|--------------------------------------|
| .1.3.6.1.2.1.1.3.0 | Systemverfügbarkeit |

### VMware-OIDs

| OID | Daten |
|--------------------------------------|--------------------------------------|
| .1.3.6.1.2.1.25.2.3.1.6.6 | Speicherauslastung |
| .1.3.6.1.4.1.6876.1.2.0 | VMware-Version |

### Synology-OIDs

| OID | Daten |
|--------------------------------------|--------------------------------------|
| .1.3.6.1.4.1.6574.1.5.1.0 | Modell |
| .1.3.6.1.4.1.6574.1.5.3.0 | DSM-Version |
| .1.3.6.1.4.1.6574.1.1.0 | Systemstatus |
| .1.3.6.1.4.1.6574.3.1.1.2.0 | Zeigt den RAID-Status an |
| .1.3.6.1.4.1.6574.1.4.2.0 | CPU-Lüfter |
| .1.3.6.1.4.1.6574.1.4.1.0 | Systemlüfter |
| .1.3.6.1.4.1.2021.11.9.0 | CPU-Auslastung |
| .1.3.6.1.4.1.6574.1.2.0 | Systemtemperatur |
| .1.3.6.1.4.1.6574.2.1.1.5.X | Status von Festplatte X (beginnt bei 0)    |
| .1.3.6.1.4.1.6574.2.1.1.6.X | Temperatur von Festplatte X (beginnt bei 0) |
| .1.3.6.1.4.1.6574.3.1.1.2.X | Status des RAID-Arrays X (beginnt bei 0) |
| .1.3.6.1.4.1.6574.6.1.1.3.1 | Anzahl der über CIFS angemeldeten Benutzer |
| .1.3.6.1.4.1.6574.6.1.1.3.2 | Anzahl der in AFP angemeldeten Benutzer |
| .1.3.6.1.4.1.6574.6.1.1.3.3 | Anzahl der über NFS angemeldeten Benutzer |
| .1.3.6.1.4.1.6574.6.1.1.3.4 | Anzahl der über FTP angemeldeten Benutzer |
| .1.3.6.1.4.1.6574.6.1.1.3.5 | Anzahl der über SFTP angemeldeten Benutzer |
| .1.3.6.1.4.1.6574.6.1.1.3.6 | Anzahl der über HTTP/HTTPS angemeldeten Benutzer |
| .1.3.6.1.4.1.6574.6.1.1.3.7 | Anzahl der über TELNET angemeldeten Benutzer |
| .1.3.6.1.4.1.6574.6.1.1.3.8 | Anzahl der über SSH angemeldeten Benutzer |
| .1.3.6.1.4.1.6574.6.1.1.3.9 | Anzahl der unter „OTHER“ angemeldeten Benutzer |

### OIDs für Synology-USVs

| OID | Daten |
|--------------------------------------|--------------------------------------|
| .1.3.6.1.4.1.6574.4.1.1.0 | Modell |
| .1.3.6.1.4.1.6574.4.2.1.0 | Status |
| .1.3.6.1.4.1.6574.4.2.12.1.0 | Last |
| .1.3.6.1.4.1.6574.4.3.1.1.0 | Status der Batterie |
| .1.3.6.1.4.1.6574.4.3.6.1.0 | Autonomie |

### Vom Plugin berechnete OIDs

| OID | Daten |
|--------------------------------------|--------------------------------------|
| sysuptime | Systemverfügbarkeit im Format |
| memoryused | Tatsächliche Speichernutzung |
| cpuused | Durchschnittliche CPU-Auslastung unter VMware |
| vmwarerunvm | Anzahl der auf VMware gestarteten VMs     |
| diskused::X | Auslastung von Festplatte X |
| networkin::X | Durchschnittliche Ausgangsbandbreite der Schnittstelle X |
| networkout::X | Durchschnittliche Eingangsdatenrate der Schnittstelle X |
| runprocess::X | Gibt die Anzahl der laufenden X-Prozesse an |

Ping
----

Für den Ping gibt es zwei mögliche Befehle:

| Steuerung | Daten |
|--------------------------------------|--------------------------------------|
| Ping | Ping-Ergebnis |
| Latenz | Latenztest |

CLI
---

Hier können Sie alle Bash-Befehle oder vom Plugin vorgefertigte Befehle verwenden:

| Steuerung | Daten |
|--------------------------------------|--------------------------------------|
| cpufreq | CPU-Frequenz |
| cputemp | CPU-Temperatur |
| cpuusage | CPU-Auslastung in % |
| memuse | % belegter Speicher |
| Swap | % belegter Swap |
| loadavg15 | Auslastung über 15 Minuten |
| Verfügbarkeit | Maschinenverfügbarkeit |
| hdduse::\#mount\# | %-Anteil der Auslastung des Einhängepunkts *mount* |

URL
---

| Steuerung | Daten |
|--------------------------------------|--------------------------------------|
| access::\#url\#::\#username\#::\#password\# | Testet den Zugriff auf eine URL mit *url*: zu testende URL (z. B. <http://www.google.fr>), *username*: Benutzername (falls erforderlich), *password*: Passwort des Benutzers (kann leer sein) |
