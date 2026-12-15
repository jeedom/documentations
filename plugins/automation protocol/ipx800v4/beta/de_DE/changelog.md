# Änderungsprotokoll IPX 800 v4

>**WICHTIG**
>
>Zur Erinnerung: Wenn keine Informationen zum Update vorhanden sind, bedeutet dies, dass es sich ausschließlich um eine Aktualisierung der Dokumentation, der Übersetzung oder des Textes handelt.

# 20/02/2025

- Behebung eines Problems beim Senden des Stoppbefehls für Rollläden
- Behebung eines Fehlers beim Sichern der IPX-Datei, wenn der Port nicht 80 ist

# 26/08/2024

- Unterstützung für EnOcean-Rollläden
- Möglichkeit, den Kommunikationsport mit der IP-Adresse zu konfigurieren (Standard: 80)
- Unterstützung benutzerdefinierter Gerätebilder (Jeedom 4.5)

# 08/01/2024

- ACHTUNG!!!!!! Änderung des Verhaltens bei den Rollläden, Umkehrung der Richtung: Das Plugin zeigt nun nicht mehr den Schließgrad in Prozent an, sondern den Öffnungsgrad in Prozent.
- Überprüfung des IPX-Rückgabecodes bei einem Befehl; im Falle eines Fehlers wiederholt Jeedom den Befehl nach 150 ms
- Vorbereitung auf Jeedom 4.4

# 07/02/2022

- Update für Jeedom 4.2

# 25/10/2021

- Vorlage hinzufügen
- Unterstützung von pulseUP und pulseDOWN zur Steuerung der Lamellen von BSO-Jalousien

# 06/07/2020

- Behebung eines Fehlers beim Auslesen des Wertes der 0-10-V-Erweiterung

# 09/05/2020

- Unterstützung für die 0-10-V-Erweiterung hinzugefügt
- Optimierung

# 30/12/2019

- Behebung eines Fehlers beim Thermostat
- Korrektur eines Fehlers in der Event-URL, die dem IPX800 übermittelt werden soll

# 18/09/2019

- Optimierungen

# 14/08/2019

- Fehlerbehebung bei den Vorlagen
- Kompatibel mit PHP 7.3

# 13/06/2019

- Einrichtung eines Systems zur täglichen automatischen Datensicherung für die ipx800v4
- PWM-Unterstützung nur für einfarbige Anzeigen
- Der Daemon muss nicht mehr bei jeder Änderung an den Geräten neu gestartet werden (wenn Sie nun ein Gerät ändern, müssen Sie den Daemon manuell neu starten)

# 24/04/2018

-	Halterung für die Fühler THL 9 bis 14

# 19/03/2018

-   Korrektur der Nummern für analoge enOcean-Sensoren

# 05/03/2018

- 	Hinzufügen des X-Dimmers (vergessen Sie nicht, bei der Konfiguration des Plugins das Kästchen „G“ für X-Dimmer-Anfragen anzukreuzen)

#  18/02/2018

-	Hinzufügen einer Option für Anfragen an den ipx800 (Möglichkeit, die Art der Anfrage auszuwählen, um die Auslastung zu reduzieren)

-   Verbesserung der enOcean-Unterstützung

-   Behebung von Fehlern beim Abrufen von Informationen aus den
Erweiterungen

-   Hinzufügen der VR-Erweiterung

-   Optimierung der Synchronisation mit dem ipx800

-   Unterstützung für THL-Module

-   Hinzufügen einer Template-Engine zur Generierung von Befehlen
