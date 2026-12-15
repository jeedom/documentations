
# BLEA-Plugin (Bluetooth-Advertisement)

Dieses Plugin ermöglicht es, Ereignisse von bestimmten Bluetooth-Geräten (wie beispielsweise den NIU-Geräten von Nodon und anderen) zu empfangen.

# Einrichtung des Plugins

> **Tipp**
>
> Um das Plugin nutzen zu können, müssen Sie es wie jedes andere Jeedom-Plugin herunterladen, installieren und aktivieren.

Anschließend gelangen Sie auf diese Seite:

![Verwaltung](../images/gestion.jpg)

Auf dieser Seite müssen Sie nur wenige Schritte ausführen. Es wird dringend empfohlen, die Installation der Abhängigkeiten zu starten (auch wenn diese als „OK“ angezeigt werden). Anschließend sollten Sie die Seite aktualisieren.

> **Wichtig**
>
> Das Wichtigste hierbei ist, Ihren Bluetooth-Controller auszuwählen

Die weitere auf dieser Seite verfügbare Option lautet: **Ausgeschlossene Geräte automatisch löschen**. Damit können Geräte aus Jeedom gelöscht werden, sobald sie ausgeschlossen wurden.

Sie können auch den Status der Abhängigkeiten überprüfen und diese neu starten. Bei Problemen mit dem Plugin sollten Sie im Zweifelsfall die Abhängigkeiten immer neu starten, auch wenn der Status „OK“ lautet.

# Das Plugin

Gehen Sie im Menü zu „Plugins“ &gt; „Hausautomationsprotokoll“, um das Plugin zu finden.

![blea Screenshot1](../images/blea_screenshot1.jpg)

Auf dieser Seite können Sie die bereits enthaltenen Module einsehen.

Im oberen Bereich dieser Seite finden Sie mehrere Schaltflächen.

- Schaltfläche „Inclusion“: Mit dieser Schaltfläche können Sie Jeedom in den Inclusion-Modus versetzen.
- Schaltfläche „Ausschluss“: Mit dieser Schaltfläche können Sie Jeedom in den Ausschlussmodus versetzen.
- Schaltfläche „Konfiguration“: Mit dieser Schaltfläche öffnen Sie das Konfigurationsfenster des Plugins.
- „Gesundheit“-Schaltfläche: Mit dieser Schaltfläche erhalten Sie einen Überblick über den Gesundheitszustand aller Ihrer Module.

![blea Screenshot2](../images/blea_screenshot2.jpg)

# Ausstattung

Wenn Sie auf eines Ihrer Module klicken, gelangen Sie zur Konfigurationsseite dieses Moduls. Wie überall in Jeedom finden Sie hier auf der linken Seite:

- Geben Sie dem Modul einen Namen.
- Aktivieren/sichtbar machen oder nicht.
- Übergeordnetes Objekt auswählen.
- Weisen Sie ihm eine Kategorie zu.
- Festlegen einer Kommunikationsüberwachungszeit für bestimmte Module.
- Einen Kommentar hinterlassen.

Auf der rechten Seite finden Sie:

- Das Geräteprofil (wird in der Regel automatisch erkannt, sofern das Modul dies zulässt).
- Wählen Sie ein Modell aus, falls für dieses Profil mehrere Modelle verfügbar sind.
- Siehe Abbildung.

# Welche Module

Derzeit werden nur bestimmte Module erkannt.

## Der Fall der NIU

Die NIU-Geräte lassen sich ganz einfach einbinden: Stellen Sie Jeedom auf „Einbinden“ und drücken Sie dann die Taste (so einfach ist das).

Sobald die NIU erstellt ist, erhalten Sie Folgendes:

![blea Screenshot3](../images/blea_screenshot3.jpg)

Sie haben somit 4 Befehle:

![blea-Befehle niu](../images/blea_commands_niu.jpg)

- Tasten-ID: Liefert eine numerische Darstellung der Art der Betätigung (ideal für Szenarien)
  - 01: Einmaliges Drücken
  - 02: Doppeltes Drücken
  - 03: Langes Drücken
  - 04: Entspannung
- Tasten: Gibt eine textuelle Darstellung der Art der Betätigung wieder
- RSSI: Gibt den Wert der Signalstärke an
- Batterie: Gibt den Ladezustand der Batterie an

## Beispiele für andere Module

Weitere Module wie beispielsweise NUT-Beacons, Fitbit-Armbänder usw. können integriert werden.

Sie ermöglichen eine Anwesenheitserkennung mit einer Erfassungsintervall von 1 Minute.

Selbstverständlich werden noch viele weitere Module hinzukommen.

# Konfiguration von Remote-Antennen

Da Bluetooth eine relativ begrenzte Reichweite hat, kann es je nach Standort Ihrer Jeedom-Box vorkommen, dass ein Teil Ihrer Wohnung außerhalb der Reichweite Ihrer Antenne liegt.
Es gibt jedoch eine Lösung: Das Netzwerk lässt sich durch die Installation zusätzlicher Antennen erweitern.

Am einfachsten ist es, einen Raspberry Pi zu verwenden (entweder einen bereits vorhandenen oder einen speziell für diesen Zweck vorgesehenen, je nachdem, welche Ausrüstung Sie bereits besitzen). Wir gehen hier davon aus, dass auf dem Raspberry Pi bereits Raspbian installiert ist und dass SSH sowie Bluetooth aktiviert sind.

## Die Niederlassung gegründet

Sie müssen die Seite des Plugins aufrufen (Plugins > Hausautomationsprotokoll) und auf „Antennen“ klicken.

1) Klicken Sie auf „Hinzufügen“
2) Wählen Sie einen Namen aus
3) Geben Sie die IP-Adresse und den Port ein (standardmäßig 22)
4) Geben Sie den Benutzernamen (standardmäßig „pi“) und das Passwort ein
5) Geben Sie das Bluetooth-Gerät auf dem Pi ein („hci0“ bei einer Standardinstallation)
6) Speichern

## Installation des Daemons

Wenn keine Fehler aufgetreten sind und Ihre Antenne im Plugin korrekt angelegt wurde, müssen Sie nun die erforderlichen Abhängigkeiten installieren und den Daemon auf der Antenne starten, der die Verbindung zwischen den Bluetooth-Geräten in Reichweite der Antenne und dem Plugin (und somit Jeedom) herstellt.

1) Klicken Sie auf die Schaltfläche „Dateien senden“. Dies kann etwas Zeit in Anspruch nehmen, bitte haben Sie etwas Geduld. Es erscheint ein grüner Balken, der den erfolgreichen Abschluss bestätigt; bei einem Problem erscheint ein roter Balken. Überprüfen Sie in diesem Fall das „Blea“-Protokoll und kontrollieren Sie die Konfiguration (IP, Benutzername, Passwort usw.).
2) Klicken Sie anschließend auf die Schaltfläche „Abhängigkeiten starten“. Auch dies kann einige Zeit dauern, bitte haben Sie etwas Geduld. Ein grünes Banner bestätigt den Erfolg, ein rotes hingegen den Misserfolg (überprüfen Sie auch hier das Blea-Protokoll).
3) Optional können Sie das Installationsprotokoll der Abhängigkeiten manuell abrufen, indem Sie auf „Abhängigkeitsprotokoll“ klicken und das Protokoll überprüfen. Eine spezielle Protokolldatei steht in den Plugin-Einstellungen zur Verfügung.
4) Wenn alles reibungslos verlaufen ist, können Sie auf „Daemon starten“ klicken. Nach maximal einer Minute sollte sich das Datum der letzten Kommunikation aktualisieren. Das bedeutet, dass der Daemon ordnungsgemäß mit dem BLEA-Plugin kommuniziert.
5) Letzter Schritt (optional, aber empfohlen): Aktivieren Sie die automatische Verwaltung des Daemons, indem Sie auf die entsprechende Schaltfläche klicken. Dadurch wird sichergestellt, dass das Plugin bei einem Verbindungsabbruch versucht, den Remote-Daemon automatisch neu zu starten (praktisch, wenn Ihr Remote-Pi vorübergehend vom Stromnetz getrennt oder nach Updates neu gestartet wurde).


# Liste der kompatiblen Geräte

Bestimmte Geräte wie das lywsd03 müssen mindestens einmal zu MiHome hinzugefügt werden, bevor sie aktiv sind.

Hier finden Sie [hier](https://compatibility.jeedom.com/index.php?v=d&p=home&search=&plugin=blea) Liste der kompatiblen Geräte
