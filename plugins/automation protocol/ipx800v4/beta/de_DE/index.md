# IPX800v4-Plugin

Mit diesem Plugin lässt sich ein IPX 800 v4 verwalten

# Einrichtung des Plugins

Nachdem Sie das Plugin heruntergeladen haben, müssen Sie es lediglich aktivieren und die für Sie zutreffenden Kontrollkästchen für die Abfragen an die IPX800v4 aktivieren (Beispiel: Aktivieren Sie „X-Dimmer“, wenn Sie einen X-Dimmer besitzen). Sie können auch die Häufigkeit der Abfragen festlegen, um die Belastung Ihrer IPX800v4 zu verringern.

> **Wichtig**
>
> Nach jeder Änderung der Frequenz oder der Anforderungen muss der Daemon neu gestartet werden, damit die Änderungen übernommen werden.

> **Wichtig**
>
> Um die Auslastung zu verringern, wird empfohlen, die Anfragen vom Typ „ALL“ zu deaktivieren und nur die für Sie relevanten APIs zu aktivieren (Einzelheiten finden Sie in der API-Dokumentation zum IPX800v4).

> **Hinweis**
>
> Auf dieser Seite können Sie den Status des Daemons einsehen, der den IPX800v4 überwacht

# Konfiguration der Geräte

Die Konfiguration der IPX800v4-Geräte ist über das Menü zugänglich
Plugins und Hausautomationsprotokolle:

Hier finden Sie alle Einstellungen für Ihre Geräte:

-   **Name des IPX800-Geräts**: Name Ihres IPX800v4-Geräts,
-   **Übergeordnetes Objekt**: Gibt das übergeordnete Objekt an, zu dem das Gerät gehört,
-   **Aktivieren**: Damit können Sie Ihre Geräte aktivieren,
-   **Sichtbar**: Macht Ihre Geräte auf dem Dashboard sichtbar,
-   **Kategorie**: Die Kategorien des Geräts (es kann mehreren Kategorien angehören),
-   **IP**: Die IP-Adresse des IPX800v4,
-   **API-Schlüssel**: API-Schlüssel des IPX800v4 (standardmäßig lautet der API-Schlüssel „apikey“)

Das Standard-Plugin erstellt nichts; das müssen Sie selbst tun, und zwar in
Je nach Ihrer Konfiguration, aber Sie werden durch den Vorgang geführt.

# Bestellung

## Aktion

Es gibt folgende Aktionsarten:

- Ein: Dient dazu, einen Ausgang (oder virtuellen Eingang) auf 1 zu setzen oder einem analogen Eingang (oder Zähler) einen Wert zuzuweisen
- Aus: Setzt einen Ausgang (oder virtuellen Eingang) auf 0.
- Umschalter: Dient dazu, den Zustand eines Ausgangs (oder eines virtuellen Eingangs) umzuschalten
- ...

Es gibt folgende Arten von Aktoren:

- Relais
- Virtueller Ausgang
- Virtueller Eingang
- Virtueller Analogeingang
- Zähler
- Steuerleitung
- ...

> **Hinweis**
>
> Bestimmte Arten von Aktoren können je nach Art der Aktion ausgeblendet werden

Je nach Art der Aktion und des Aktors stehen Ihnen dann verschiedene Parameter zur Verfügung, darunter:

- Relaisnummer
- Nummer des virtuellen Ausgangs
- Nummer des virtuellen Eintrags
- Nummer des Analogeingangs und zuzuweisender Wert (leer lassen, wenn Sie die Auswahl mit dem Schieberegler vornehmen möchten)
- Zählerstand und Vorgang (z. B. +200 oder -100)
- Nummer des Steuerdrahts sowie Wert des Befehls (0 Komfort, 1 Eco, 2 Frostschutz, 3 Aus, 4 Komfort-1, 5 Komfort-2)
- ...

## Info

Es gibt verschiedene Typen (je nach Ihren Erweiterungen):

- Relais
- Digitaler Eingang
- Virtueller Eingang
- Virtueller Ausgang
- Watchdog
- EnOcean
- Analoger Eingang
- Virtueller Analogeingang
- Zähler
- Rollladen: Option in der Form 1-3 für Rollladen 3 der Erweiterung VR 1
- THL: in der Form 1-TEMP für die Temperatur von Sensor 1, 3-HUM für die Luftfeuchtigkeit von Sensor 3 oder 2-LUM für die Helligkeit von Sensor 2
- 0–10-V-Erweiterung
- Steuerleitung
- Dimmer
- PWM
- Thermostat
- EnOcean
- ...

Je nach Typ fragt Jeedom nach der Nummer der gewünschten Information

# Übertragung von Informationen vom IPX an Jeedom

Um ein erneutes Abrufen der Informationen in Jeedom oder zu häufige Abfragen (die den IPX800v4 beeinträchtigen können) zu vermeiden, kann man den IPX800v4 anweisen, die Informationen an Jeedom zu übermitteln (Achtung: Dies ist nicht für alle Ein-/Ausgangstypen möglich).

Hier ist die Syntax, die in einem IPX-Push verwendet werden muss für:

- Aktualisierung aller digitalen Eingänge: ``/core/api/jeeApi.php?type=ipx800v4&apikey=XXX&typeData=allD&data=$D``
- Aktualisierung aller Relais: ``/core/api/jeeApi.php?type=ipx800v4&apikey=XXX&typeData=allR&data=$R``
- Aktualisierung aller virtuellen Ausgänge: ``/core/api/jeeApi.php?type=ipx800v4&apikey=XXX&typeData=allVO&data=$VO``

Anschließend müssen Sie für jeden Typ (Eingang, Relais...) eine Szene erstellen mit:

- Veranstaltung: ``ON EVENT`` und den gewünschten Typ auswählen (z. B. Physikalische Ausgänge)
- Aktion: ``ON``
- Ergebnis: ``PUSH`` und wählen Sie den entsprechenden Push aus (z. B. Jeedom Relais)

# Vorlage

Um Ihnen dabei zu helfen, gibt es eine Vorlage, mit der Sie bestimmte Befehlstypen auf einen Schlag und schneller erstellen können.
