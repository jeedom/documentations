# Open Enocean-Plugin

Dieses Plugin sorgt für Enocean-Kompatibilität.

# Konfiguration

## Einrichtung des Plugins

> **Tipp**
>
> Um das Plugin nutzen zu können, müssen Sie es wie jedes andere Jeedom-Plugin herunterladen, installieren und aktivieren.

> **Wichtig**
>
> Das Wichtigste hierbei ist, Ihren USB-Controller auszuwählen (Sie können „Auto“ wählen; dies funktioniert für den Enocean USB300-Stick). Bei allen anderen Modellen sollten Sie ihn besser aus der Liste auswählen:

-   USB300: EnOcean\_GmbH EnOcean\_USB\_300\_DB
-   USB310: FTDI FT232R_USB_UART
-   Jeedom Smart: ttyS1

Die weitere auf dieser Seite verfügbare Option lautet: **Ausgeschlossene Geräte automatisch löschen**. Damit können Geräte aus Jeedom gelöscht werden, sobald sie ausgeschlossen werden.

Sie können auch den Status der Abhängigkeiten überprüfen und diese neu starten. Bei Problemen mit dem Plugin sollten Sie die Abhängigkeiten im Zweifelsfall immer neu starten, auch wenn der Status „OK“ lautet.

## Kompatibilität

Hier finden Sie [hier](https://compatibility.jeedom.com/index.php?v=d&p=home&plugin=openenocean) Liste der mit dem Plugin kompatiblen Module

# Das Plugin

Gehen Sie zum Menü „Plugins/Protokoll“, um das Plugin zu finden.

Auf dieser Seite sehen Sie die bereits enthaltenen Module.

Im oberen Bereich dieser Seite finden Sie mehrere Schaltflächen (die je nachdem, ob Sie sich im Expertenmodus befinden oder nicht, sichtbar sind)

-   Schaltfläche „Hinzufügen“: Ermöglicht das Hinzufügen bestimmter Module, die keine Kopplung erfordern oder für die Befehle von Jeedom gesendet werden müssen
-   Schaltfläche „Inclusion“: Mit dieser Schaltfläche können Sie Jeedom in den Inclusion-Modus versetzen (es gibt mehrere Modi, derzeit ist jedoch nur der erste verfügbar).
-   Schaltfläche „Ausschluss“: Mit dieser Schaltfläche können Sie Jeedom in den Ausschlussmodus versetzen.
-   Schaltfläche „Konfiguration“: Mit dieser Schaltfläche öffnen Sie das Konfigurationsfenster des Plugins
-   Schaltfläche „Gesundheit“: Über diese Schaltfläche erhalten Sie einen Überblick über den Gesundheitszustand aller Ihrer Module

# Ausstattung

Wenn Sie auf eines Ihrer Module klicken, gelangen Sie zur Konfigurationsseite dieses Moduls:

-   Dem Modul einen Namen geben
-   Aktivieren/sichtbar machen oder nicht
-   Übergeordnetes Objekt auswählen
-   Eine Kategorie zuweisen
-   Festlegen einer Kommunikationsüberwachungszeit für bestimmte Module
-   Kommentar hinterlassen

Auf der rechten Seite finden Sie:

-   Das Geräteprofil (wird in der Regel automatisch erkannt, sofern das Modul dies zulässt)
-   Wählen Sie ein Modell aus, falls für dieses Profil mehrere Modelle verfügbar sind
-   Bild anzeigen

# Ausstattung mit Konfiguration

Bei einigen Modulen gibt es möglicherweise eine Schaltfläche „Konfigurieren“. Wenn Sie darauf klicken, gelangen Sie zu einer Seite, auf der Sie das Modul konfigurieren können.

> **Wichtig**
>
> Hier müssen Sie lediglich alle Optionen auswählen und auf „Übernehmen“ klicken. (Achtung: Es werden alle Einstellungen gesendet, überprüfen Sie daher bitte sorgfältig, ob alles korrekt ist.)

# Kompatibilitätsliste

Hier finden Sie [hier](https://compatibility.jeedom.com/index.php?v=d&p=home&search=&plugin=openenocean) eine Kompatibilitätsliste der Module mit den jeweiligen Einbindungsverfahren, sofern diese spezifisch sind.
