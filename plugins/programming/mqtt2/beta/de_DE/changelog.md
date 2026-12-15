# Änderungsprotokoll MQTT Manager

>**WICHTIG**
>
>Zur Erinnerung: Wenn keine Informationen zum Update vorhanden sind, bedeutet dies, dass es sich ausschließlich um eine Aktualisierung der Dokumentation, der Übersetzung oder des Textes handelt.

- Konfiguration für Shelly 1PM Gen4 hinzufügen
- Verbesserte Verwaltung der MQTT-Authentifizierung beim Speichern #55
- Behebung des Problems, dass Nachrichten verloren gingen, wenn während eines Zyklus mehrere Payloads kurz nacheinander bei einem Thema eintrafen (die in der Warteschlange befindlichen Nachrichten werden nun gesendet, bevor sie überschrieben werden). Behebt insbesondere das Problem bei den Sensoren vom Typ „Shelly Wave Door/Window“ (Door state / Door state (simple)) in der zwavejs-ui-Schnittstelle.
- Behebung eines Fehlers bei der Initialisierung der Passwörter, der bei der Erstinstallation ein Aktualisieren der Seite erforderlich machte
- Fehlerbehebung
- Code- und Leistungsoptimierung

# 01/12/2025

- Korrektur für die Anzeige des Zustands der Batterie im MQTT-Link-Modus

# 16/05/2025

- Hinzufügen der Vorlage „She“ – MIO MQTT-Karte

# 25/11/2024

- Plugin, kompatibel mit Debian 11 und höher

# 07/10/2024

- Behebung eines Problems, durch das bestimmte Nachrichten möglicherweise doppelt verarbeitet wurden

# 01/10/2024

- Behebung eines Fehlers bei der Anwendung bestimmter Vorlagen

# 22/09/2024

- Behebung einer Warnmeldung beim Start des Daemons
- Behebung eines Fehlers mit Node.js 20
- Wenn es sich bei einem Befehl um einen binären oder numerischen Befehl handelt und Jeedom ein Array oder Objekt empfängt, wird der Wert ignoriert (behebt ein Problem mit den Shelly 2.5).
- Behebung eines Fehlers bei der Verwaltung der Batterien von Geräten, die mit Jeedom verbunden sind

# 09/09/2024

- Implementierung von Optimierungsmaßnahmen für die Verwaltung der mit Jeedom 4.5 verbundenen Geräte
- Hinzufügen einer Sicherheitsmaßnahme, um zu verhindern, dass ein von einem Plugin verwendetes Thema in den Stammordner verschoben wird
- Hinzufügen eines Assistenten, um zwei Jeedom-Geräte einfach mit Mosquitto zu verbinden
- Es wurde die Möglichkeit hinzugefügt, Informationen an die Jeedom-Cloud zu senden, damit zwei Jeedom-Systeme über das Internet miteinander kommunizieren können (derzeit noch nicht für Benutzer verfügbar)
- Standardmäßige Aktivierung der automatischen Erkennung (kann unter „Plugin“ -> „Programmierung“ -> „MQTT-Manager“ deaktiviert werden)
- Behebung eines Fehlers beim Erstellen des Befehls zur Anzeige des Status eines entfernten Jeedom-Geräts (über das Jeedom-Monitor-Gerät des virtuellen Plugins)
- Hinzufügen des SYS-Themas (um interne MQTT-Informationen zu erhalten)
- Hinzufügen einer Vorlage „mosquitto.sys“, mit der Informationen über den Broker abgerufen werden können (empfangene/gesendete Nachrichten insgesamt/pro Minute/pro 5 Minuten/pro 15 Minuten, Speicherauslastung ...)
- Überprüfung des Listenner bei jedem Start des Daemons

# 20/08/2024

- Hinzufügen einer Online- und Offline-Meldung beim Starten und Beenden (beabsichtigt oder unbeabsichtigt) des Daemons in topic_racine/state
- Wenn Sie ein Jeedom::Monitor-Gerät über das virtuelle Plugin haben, fügt das Plugin automatisch den Befehl „state“ (online oder offline) hinzu. Wenn Sie dieses Gerät bereits haben, müssen Sie die Erkennung neu starten.
- Behebung eines Fehlers bei der Übertragung des tatsächlichen Gerätetyps (bei der Übertragung von Geräten zwischen Jeedom)
- Behebung eines Fehlers beim Duplizieren der Aufgabe zum Abhören von Ereignissen
- Bei exportierten Geräten zeigt Jeedom das Plugin-Symbol an, sofern das Quell-Plugin auf dem Ziel-Jeedom vorhanden ist.
- Keine Fehler in den Protokollen bei der Befehlsübertragung (verhindert einen Absturz von Jeedom, wenn der Daemon beendet wird)
- Bessere Verwaltung von verwaisten Bestellungen
- Behebung eines Fehlers bei der Ausführung von Befehlen vom Typ „Nachricht“

# 12/08/2024

- Behebung eines Fehlers beim Senden von Geräten über das Konfigurationsfenster
- Hinzufügen einer Schaltfläche zum Anzeigen der Mosquitto-Protokolle (sofern sich Mosquitto im lokalen Broker-Modus befindet)
- Aktualisierung der Dokumentation, um besser zu erklären, wie Themen zwischen zwei Mosquitto-Instanzen synchronisiert werden

# 10/08/2024

- Behebung eines Fehlers beim Senden von Batterien (Methode ohne statischen Aufruf)

# 09/08/2024

- Verbesserung der Anzeige des Konfigurationsfensters für die übertragenen Geräte
- Behebung eines Fehlers bei verwaisten Befehlen bei der Übertragung über MQTT

# 08/08/2024

- Für Geräte, die Daten über MQTT übertragen, sendet das Plugin nun jede Nacht den Stand der Batterie
- Das Plugin zur Verwaltung des zwischen Jeedom übertragenen Zustands der Batterie
- Korrekte Verwaltung der Aktualisierungsbefehle für Widgets auf Geräten, die über Jeedom übertragen werden
- Beim Senden der Erkennung zwischen Jeedom werden auch die Werte der Befehle übertragen (man muss nicht mehr auf eine Aktualisierung des Werts warten, um ihn auf dem Zielgerät zu erhalten). Dazu muss die Erkennung erneut gesendet werden.
- Bei der Übertragung von Geräten an Jeedom berücksichtigt das Plugin nun den tatsächlichen Gerätetyp, um die Kompatibilität mit mobilen Apps zu gewährleisten. Dazu muss die Erkennung erneut durchgeführt werden.
- Hinzufügen eines globalen Konfigurationsfensters für die Geräteübertragung zwischen Jeedom

# 05/08/2024

- Ab Jeedom 4.4.8 besteht die Möglichkeit, nicht mehr alle Geräte an den MQTT-Broker zu senden, sondern nur bestimmte (einzustellen in den erweiterten Einstellungen des zu übertragenden Geräts)
- Fehlerbehebung (insbesondere hinsichtlich der Kompatibilität mit PHP 8)
- Discovery zwischen Jeedom-Systemen (um zwei Jeedom-Systeme über MQTT miteinander kommunizieren zu lassen)
- Möglichkeit, auf der Konfigurationsseite des Plugins das Abonnement eines Plugins zu kündigen

# 22/03/2024

- Behebung eines Problems unter PHP 8
- Behebung eines Fehlers unter Debian 12

# 23/02/2024

- Entfernung eines startbaren Daemon-Checks (wird in jedem Fall beim Start des Daemons durchgeführt)

# 15/01/2024

- Vorbereitung auf Jeedom 4.4
- Verbesserung der Verwaltung von Mosquitto unter Docker

# 27/10/2023

- Behebung eines Fehlers bezüglich des Daemon-Status (wird als „gestartet“ angezeigt, obwohl er nicht läuft)

# 05/10/2023

- Behebung eines Fehlers im Broker-Status

# 02/10/2023

- Möglichkeit, die Standard-QOS-Einstellungen anzupassen
- Fehlerbehebung
- Einführung des automatischen Erkennungssystems
- Verbesserung der Verwaltung von Mosquitto im lokalen Modus

# 22/03/2023

- Fehlerbehebung

# 07/03/2023

- Einführung eines Auto-Discovery-Systems für bestimmte Module in der Beta-Phase (esphome, tasmota und shelly)
- Hinzufügen des Modulbildes
- Behebung eines Fehlers bei der Client-ID (bei mehreren Jeedom-Instanzen auf demselben Broker)
- Unterstützung einer Unterebene in den Ausrüstungsthemen
- Fehlerbehebung

# 23/12/2022

- Behebung eines Fehlers bezüglich der maximal zulässigen Zeit für die Installation von Abhängigkeiten
- Einführung eines Vorlagensystems für Geräte (Beta)

# 18/11/2022

- Hinzufügen einer Meldung, die dazu auffordert, die Berechtigungen für die Ordner vor der Installation von Mosquitto wiederherzustellen, falls der Fehler **Kein SSL-Ordner gefunden** auftritt

# 13/11/2022

- Auf der Seite mit den allgemeinen Einstellungen des Plugins wurde eine Schaltfläche hinzugefügt, über die ein lokaler Mosquitto-Broker deinstalliert werden kann
