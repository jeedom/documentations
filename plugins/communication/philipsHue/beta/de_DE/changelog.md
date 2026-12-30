# Änderungsprotokoll Philips Hue

# Änderungsprotokoll für das Philips Hue-Plugin

>**WICHTIG**
>
>Zur Erinnerung: Wenn keine Informationen zum Update vorhanden sind, bedeutet dies, dass es sich ausschließlich um eine Aktualisierung der Dokumentation, der Übersetzung oder des Textes handelt.

# 30/12/2026

- Behebung eines 500-Fehlers unter PHP 8, der die Aktualisierung von Komponenten verhinderte, wenn eine Lampe ungültige Farbkoordinaten zurückgab

# 11/12/2026

- Behebung eines Fehlers 500 bei der Synchronisierung einer Lampe ohne Helligkeitswert
- Sensoren: Unterdrückung von PHP-Warnungen und Aktualisierung von Befehlen mit einem leeren Wert, wenn die Brücke keine Daten sendet
- Hinzufügen des Bildes des TRADFRI Driver 30W

# 22/09/2024

- Behebung einer Warnmeldung beim Start des Daemons
- Behebung eines Problems mit Node.js 20
- Behebung einer Warnmeldung

# 13/08/2024

- Behebung eines Fehlers bei der Erkennung des Daemon-Status
- Verbesserung der Befehle zum Ein- und Ausschalten der Sensoren
- Verwaltung von Modulen mit mehreren Instanzen desselben Dienstes (z. B. Module mit zwei Relaisausgängen)
- Optimierung des Daemons

# 28/02/2024

- Bessere Handhabung von Fällen, in denen zwei Szenen denselben Namen haben
- Fehlende Bilder für die Module hinzufügen

# 10/02/2024

- Fehlerbehebung

# 07/02/2024

- Behebung eines Fehlers, der bei der Synchronisierung die Konfiguration der Befehle für Räume, Lampengruppen und Zonen veränderte

# 25/01/2024

- Verbesserung des Übergangsmanagements

# 24/01/2024

- Behebung eines Fehlers, der in bestimmten Fällen dazu führen konnte, dass Ereignisse doppelt angezeigt wurden.

# 19/01/2024

- Workaround zur Behebung des Helligkeitsfehlers beim Einschalten von Hue API v2

# 17/01/2024

- Wiederherstellung der vorherigen Helligkeit beim Einschalten
- Hinzufügen von Übergängen zu Zonen, Räumen und gruppierten Leuchten
- Komplette Überarbeitung der Befehlserstellung: Es ist keine Konfiguration mehr erforderlich, damit Ihre Lampe die richtigen Befehle erhält – alles wird über die Bridge gesteuert.
- Hinzufügen des Befehls „alerte“
- WICHTIG: Bei Nutzern mit Steckdosen kann es zu einem Fehler bei der Synchronisierung kommen. Entfernen Sie daher bei den Steckdosen den Befehl „Status“ und starten Sie die Synchronisierung erneut.

# 16/01/2024

- Hinzufügen von Produktabbildungen für HUE-Produkte (LTV001, LTA011, LTA009, 5047431P6, 929003479601)

# 15/01/2024

- Verbesserung des Übergangsmanagements
- LTC002 (Hue Ambiance Ceiling)

# 10/01/2024

- Unterstützung von Szenarien in Zonen

# 08/01/2024

- Komplette Neuprogrammierung des Plugins zur Nutzung der Hue 2.0-API
- Muss neu synchronisiert werden, damit es funktioniert
- ACHTUNG: Bei den Sensoren ändern sich die Befehle komplett, daher müssen Sie Ihre Szenarien überarbeiten.
- WICHTIG: Bestimmte Befehle stehen in dieser neuen Version nicht mehr zur Verfügung, darunter Warnmeldungen, der Regenbogen und Animationen.
- WICHTIG: Die Szenen gehören nun zum Typ „Action Other“, daher gibt es den Befehl „pas scene“.
- SEHR WICHTIG: Nur die Bridge v2 ist kompatibel. Wenn Sie die Bridge v1 verwenden, dürfen Sie auf keinen Fall ein Update durchführen, da Philips Hue die API v2 nicht auf die Bridge v1 portiert hat.


# 04/10/2021

- Modul hinzufügen
- Fehlerbehebung

# 16/06/2021

- Korrektur von „adaptive_light“ zu „adaptive_lighting“

# 07/06/2021

- Hinzufügen einer „adaptive_light“-Animation
- Behebung eines Problems bei der Erkennung von Szenen auf der zweiten Hue-Brücke

# 15/03/2021

- Hue White Bulb A67 E27 1600 lm hinzugefügt
- Optimierungen und Fehlerbehebungen
- Modernisierung der Benutzeroberfläche
- Bildoptimierung
- Hinzufügen des neuen Hue-Dimmerschalters
- Hinzufügen des Smart Plugs (derzeit nur Ein/Aus, keine Statusrückmeldung)

# 11/12/2020

- Behebung eines Fehlers, der beim Deaktivieren eines Sensors zu einer CPU-Überlastung führte (der Daemon muss nach dem Update neu gestartet werden, damit die Korrektur wirksam wird)

# 25/06/2020

- Unterstützung mehrerer Bridges (derzeit 2)

# 11/05/2020

- Hinzufügen eines Befehls, um festzustellen, ob die Glühbirne erreichbar ist oder nicht

# 02/01/2020

- Bild für generische Glühbirnen hinzufügen

# 10/10/2019

- Korrektur des Zurücksetzens des Lampenstatus auf 0 beim erneuten Einschalten

# 23/09/2019

- Fehlerbehebung
- Optimierungen

# 01/08/2019

- Unterstützung für Feller EDIZIOdue colore
- Verbesserung der Synchronisationsprotokolle

# 24/04/2019

- Hinzufügen einer Schaltfläche zum Löschen einer Bestellung
- Korrektur der Konfigurationen für die Ikea-Glühbirnen (Achtung: Diese müssen aus Jeedom gelöscht und die Synchronisierung erneut durchgeführt werden)

# 20/04/2019

- Unterstützung für SML002
- Unterstützung der Statusrückmeldung der OSRAM SMART-Steckdosen (Achtung: erfordert eine erneute Einbindung)

# 17/01/2019

- Hinzufügen der Lampe LTC016
- Hinzufügen einer Schaltfläche zum Synchronisieren auf der Seite zur Geräteverwaltung

# 16/01/2019

- Hinzufügen von Konfigurationen für generische farbige und nicht farbige Leuchten
- Unterstützung für Niko 4-Tasten-Schalter
- Fehlerbehebung

# 15/01/2019

- Aktualisierung der Dokumentation
- Behebung eines Fehlers bezüglich des Zustands der Schaltflächen beim Neustart der Bridge
- Hue Lightstrip Outdoor hinzufügen

# 16/10/2018

- Behebung eines Fehlers bei der Umkehrung der Anwesenheitserkennung für den Bewegungssensor (bei bereits erstellten Einträgen muss das Kontrollkästchen „Umkehrung“ in der Zeile des Befehls „Anwesenheit“ aktiviert werden)

# 12/10/2018

- Behebung eines Fehlers beim Status von Räumen (eingeschaltet/ausgeschaltet), wenn sich darin keine farbige Lampe befindet
- Ergänzung RB 145
- Ergänzung LPT003

# 09/07/2018

- Hinzufügen des „Living White Plug“

# 27/06/2018

- Fehlerbehebung (Danke an @mixman68)

# 31/05/2018

-	LTC001 (Hue Ambiente Deckenleuchte)

# 14/04/2018

- Korrektur der Uhrzeit der Sensorwerte
- FLOALT-Paneel WS 30x90
- TRADFRI Glühbirne E14 WS opal 400 lm
-	TRADFRI E27 WS Opal 980 lm
-	TRADFRI E27, farbig, 600 lm

# 23/02/2018

-	TRADFRI Glühbirne E27 W, opal, 1000 lm
-	TRADFRI GU10-Glühbirne WS 400 lm
-	TRADFRI Glühbirne E27 opal 1000 lm

# 21/01/2018

- Umstellung auf das neue Dokumentationssystem
- Hinzufügung des Modells MWB001
- Das Modell ltw010 wurde hinzugefügt
- OSRAM-Modell hinzugefügt
- Das Modell TRADFRI Glühbirne GU10 W 400 lm wurde hinzugefügt

# 20/11/2017

- Hinzufügung des Modells LCT015

# 28/03/2017

- Hinzufügen von Sonnenauf- und -untergangsanimationen (Achtung: alle
(Lampen sind nicht unbedingt kompatibel)

# 21/01/2017

- Unterstützung für Hue Motion
- Unterstützung für den Hue Tap
- Anpassung der Szenen
- Korrektur der Farbverschiebung
- Hinzufügen von Bildern der Module
- Unterstützung weiterer Module
- Einführung der Farbtemperaturregelung
