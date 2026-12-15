# Kamera-Plugin

# Beschreibung

Plugin zum Einrichten und Verwalten von WLAN-Kameras (Anzeige und Aufzeichnung).

# Einrichtung des Plugins

Nach der Installation des Plugins müssen Sie es lediglich aktivieren. In den Einstellungen des Plugins müssen einige Parameter eingegeben werden:

-   **Speicherpfad**: Gibt den Pfad an, in dem Jeedom die von Ihren Kameras aufgenommenen Bilder speichern soll (es wird davon abgeraten, diesen zu ändern). Befindet sich der Pfad nicht im Installationsverzeichnis von Jeedom, können Sie die Aufnahmen nicht in Jeedom anzeigen.
-   **Maximale Größe des Ordners (MB)**: Gibt die maximal zulässige Größe des Ordners an, in dem die Aufzeichnungen gespeichert werden (es wird davon abgeraten, diese Einstellung zu ändern). Wenn dieses Kontingent erreicht ist, löscht Jeedom die ältesten Aufzeichnungen.
-   **Das Kamera-Plugin muss auf Interaktionen reagieren**: Schlüsselwörter/Sätze, auf die das Plugin über Jeedom-Interaktionen reagiert.
-   **Panel**: Ermöglicht die Anzeige des Panels (Menü „Startseite“ → „Kamera“) und bietet einen Überblick über alle Ihre Kameras (siehe weiter unten). Vergessen Sie nicht, das Panel in den Plugin-Einstellungen zu aktivieren, um später darauf zugreifen zu können.

## Kompatibilität

Hier finden Sie [hier](https://compatibility.jeedom.com/index.php?v=d&p=home&plugin=camera) Liste der mit dem Plugin kompatiblen Module

# Konfiguration der Geräte

## Ausstattung

Hier finden Sie die wichtigsten Informationen zu Ihrer Kamera:

-   **Name des Kamerageräts**: Name Ihres Kamerageräts.
-   **Übergeordnetes Objekt**: Gibt das übergeordnete Objekt an, zu dem das Gerät gehört.
-   **Aktivieren**: Damit können Sie Ihre Geräte aktivieren.
-   **Sichtbar**: Macht es auf dem Dashboard sichtbar.
-   **IP**: Die lokale IP-Adresse Ihrer Kamera.
-   **Port**: Der Port, über den die Verbindung zur Kamera hergestellt werden soll.
-   **Protokoll**: Das Kommunikationsprotokoll Ihrer Kamera (http oder https).
-   **Benutzername**: Benutzername für die Anmeldung bei der Kamera (falls erforderlich). Achtung: Das Plugin unterstützt keine Sonderzeichen (Sie dürfen daher nur Ziffern sowie Klein- und Großbuchstaben verwenden).
-   **Passwort**: Passwort für die Anmeldung bei der Kamera (falls erforderlich). Achtung: Das Plugin führt bei bestimmten Kameras eine URL-Kodierung für den Benutzernamen und das Passwort durch, was bei anderen Kameras jedoch zu Problemen führen kann. Sollten Sie Probleme haben, versuchen Sie es ohne Sonderzeichen (beschränken Sie sich auf Ziffern sowie Klein- und Großbuchstaben).
-   **Snapshot-URL**: URL des „Snapshots“ der Kamera. Diese variiert je nach Kamera. Achten Sie darauf, keine Stream-URL einzugeben, da dies zu einem Absturz von Jeedom führen kann. Sie können die Tags \#username\# und \#password\# hinzufügen, die bei Verwendung dieses Befehls automatisch durch den Benutzernamen und das Passwort ersetzt werden.
-   **URL des Streams**: URL des Videostreams der Kamera vom Typ ``rtsp://#username#:#password#@#ip#:554/videoMain`` (Beispiel für Foscam-Kameras).
-   **RTSP-Stream**: Wenn Sie sich im Videostream-Modus befinden (URL des Streams eingegeben), können Sie die Kamera als Videostream statt als Einzelbilder anzeigen. Achtung: Diese Option beansprucht sehr viele Ressourcen und führt dazu, dass das erste Bild erst sehr langsam angezeigt wird.
-   **RTSP-Stream in H.264 konvertieren**: Wenn Ihre Kamera auf den H.265-Videocodec eingestellt ist, wird der Stream in Echtzeit in H.264 konvertiert. Achtung: Diese Option beansprucht sehr viele Ressourcen und erhöht die Verzögerung.
-   **Vorschau**: Hiermit können Sie überprüfen, ob Jeedom den Videostream korrekt empfängt (denken Sie daran, vor dem Test eine Sicherungskopie zu erstellen, um zu sehen, ob Ihre Änderungen funktionieren).
-   **Option „Videostream“**: Wenn Sie sich im Videostream-Modus befinden (URL des Streams eingegeben), können Sie hier zusätzliche Parameter an ffmpeg und avconv übergeben (nur für Experten)
-   **Modell**: Hier können Sie das Kameramodell auswählen. Achtung: Wenn Sie das Modell ändern, werden Ihre Konfigurationseinstellungen überschrieben.

Die ONVIF-Einstellungen:
-   **ONVIF-Port**: Der für ONVIF verwendete Port
-   **Profil-Token**: Token zum Auslösen von Befehlen über ONVIF
-   **X-, Y- und Z-Geschwindigkeiten**: Bewegungsgeschwindigkeit der PTZ-Kamera (zwischen 0 und 1)
-   **Verzögerung vor Stop-Befehl (in ms)**: Verzögerung vor dem PTZ-Stop-Befehl
    - Der Stoppbefehl muss bei jedem PTZ-Bewegungsbefehl in das dafür vorgesehene Feld eingegeben werden

> **HINWEIS**
>
> Hier finden Sie [hier](https://www.ispyconnect.com/cameras) Konfigurationen für zahlreiche Kameras, sodass Sie Ihre Kamera selbst in Jeedom integrieren können, falls sie nicht in der Liste aufgeführt ist

## Bild

In diesem Bereich können Sie die Bildqualität konfigurieren. Jeedom verkleinert oder komprimiert das Bild, bevor es an Ihren Browser gesendet wird. Dadurch wird die Bildwiedergabe flüssiger (da die Bilder weniger Speicherplatz beanspruchen). In diesem Bereich können Sie auch die Anzahl der pro Sekunde anzuzeigenden Bilder festlegen. Alle Einstellungen sind unterteilt in: Mobil/Desktop und Miniaturansicht/Normal.

-   **Aktualisierungsintervall(e)**: Zeitabstand in Sekunden zwischen der Anzeige zweier Bilder (hier können Sie Werte unter 1 eingeben).
-   **Komprimierung (%)**: Je niedriger der Wert, desto weniger wird das Bild komprimiert; bei 100 % erfolgt keine Komprimierung.
-   **Größe (% – 0: automatisch)**: Je höher der Prozentsatz, desto näher liegt die Bildgröße an der Originalgröße. Bei 100 % findet keine Größenanpassung des Bildes statt.

> **HINWEIS**
>
> Wenn Sie eine Komprimierung von 0 % und eine Größe von 100 % einstellen, wird Jeedom das Bild im Normalmodus nicht verändern. Dies gilt jedoch nicht für den Miniaturmodus, in dem die maximale Bildgröße 360 px beträgt.

## Aufnahme

-   **Maximale Aufnahmedauer**: Maximale Dauer der Aufnahmen.
-   **Immer als Video aufzeichnen**: Zwingt Jeedom dazu, die Aufzeichnungen vor der Speicherung immer in ein Video umzuwandeln.
-   **Bildrate des Videos**: Anzahl der Bilder pro Sekunde in den Videos.
-   **Alle Aufnahmen der Kamera löschen**: Löscht alle Aufnahmen und Aufzeichnungen der Kamera.

## Stromversorgung

-   **Einschaltbefehl**: Befehl zum Einschalten der Stromversorgung der Kamera.
-   **Aus-Schalter**: Schalter zum Unterbrechen der Stromversorgung der Kamera.

## Steuerungen

-   **ID** des Befehls (zur Verwendung mit Befehlen vom Typ „info“, um beispielsweise Bewegungsdaten der Kamera über die API an Jeedom zu übermitteln, siehe weiter unten)
-   **Name** des Befehls mit der Möglichkeit, stattdessen ein Symbol einzufügen (um es zu entfernen, muss man auf das betreffende Symbol doppelklicken)
-   **Typ** und Untertyp des Befehls
-   **Befehl**, der an die Kamera gesendet werden muss, um eine Aktion auszuführen (Umschaltung in den Nachtmodus, PTZ usw.). Sie können die Tags \#username\# und \#password\# verwenden, die bei Verwendung dieses Befehls automatisch durch den Benutzernamen und das Passwort ersetzt werden.
-   **Stoppbefehl**: Bei PTZ-Kameras gibt es oft einen Befehl, der die Bewegung stoppt; diesen muss hier angegeben werden
-   **Anzeigen**: Legt fest, ob der Befehl auf dem Dashboard angezeigt wird oder nicht
-   **Erweiterte Konfiguration (kleine Zahnräder)**: Ermöglicht die Anzeige der erweiterten Konfiguration der Steuerung (Protokollierungsmethode, Widget usw.)
-   Testen: Ermöglicht das Testen des Befehls
-   **Löschen (Minuszeichen)**: Zum Löschen des Befehls

# Das Widget

Hier werden das Kamerabild, die in der Konfiguration festgelegten Befehle, der Befehl zum Aufnehmen eines Bildes, der Befehl zum Starten einer Serienaufnahme sowie der Befehl zum Durchblättern dieser Aufnahmen angezeigt.

> **TIPP**
>
> Auf dem Dashboard und dem Bedienfeld kann die Größe des Widgets an die eigenen Bedürfnisse angepasst werden.

Durch einen Klick auf das Bild wird dieses in einem separaten Fenster und in größerem Format angezeigt.

Wenn Sie auf den letzten Befehl klicken, um die Screenshots durchzublättern, werden diese angezeigt.

Hier finden Sie alle Screenshots, sortiert nach Tag und Datum. Für jeden einzelnen können Sie:

-   Zum Vergrößern bitte auf das Bild klicken
-   Herunterladen
-   es löschen

Auf dem Handy sieht das Widget etwas anders aus: Wenn Sie auf das Kamerabild tippen, wird dieses vergrößert angezeigt und Sie sehen die verfügbaren Steuerungsoptionen.

# Die Bedienfelder

Das Kamera-Plugin stellt außerdem ein Bedienfeld zur Verfügung, über das Sie alle Ihre Kameras auf einen Blick sehen können. Sie finden es unter „Startseite“ → „Kamera“.

> **HINWEIS**
>
> Um diese Funktion zu nutzen, muss sie auf der Konfigurationsseite des Plugins aktiviert werden.

Es ist natürlich auch auf dem Handy über „Plugin → Kamera“ verfügbar.

# Aufzeichnung und Versand von Bildaufnahmen

Dieser etwas spezielle Befehl ermöglicht es, nach der Erstellung eines Screenshots diesen zu versenden (kompatibel mit dem Slack-, E-Mail- und Weiterleitungs-Plugin).

Die Konfiguration ist recht einfach: Sie rufen die Aktion zum Senden eines Screenshots (mit dem Namen „Aufzeichnung“) in einem Szenario auf. Im Titelbereich geben Sie die Optionen ein.

Standardmäßig reicht es aus, die gewünschte Anzahl an Screenshots in das Feld „Anzahl der Screenshots oder Optionen“ einzugeben, aber Sie können mit den Optionen noch weiter gehen (siehe Details unten unter „Erweiterte Optionen für Screenshots“). Im Abschnitt „Nachricht“ müssen Sie nur noch den Befehl des Plugins (derzeit Slack, E-Mail oder Weiterleitung) angeben, der den Versand der Screenshots übernimmt. Sie können mehrere Befehle durch && trennen.

## Erweiterte Aufnahmeoptionen

-   ``nbSnap`` : Anzahl der Aufnahmen; sofern nicht anders angegeben, werden so lange Aufnahmen gemacht, bis ein Befehl zum Beenden der Aufzeichnung oder zum Stoppen der Kamera erteilt wird
-   ``delay`` : Zeitabstand zwischen zwei Aufnahmen; sofern nicht anders angegeben, beträgt der Zeitabstand 1 s
-   ``wait`` : Wartezeit vor Beginn der Erfassung; wenn nicht angegeben, erfolgt keine Übertragung
-   ``sendPacket`` : Anzahl der Erfassungen, bei deren Erreichen das Senden eines Erfassungspakets ausgelöst wird; sofern nicht anders angegeben, werden die Erfassungen erst am Ende gesendet
-   ``movie=1`` : Sobald die Aufzeichnung beendet ist, werden die Bilder in ein Video umgewandelt
-   ``sendFirstSnap=1`` : Senden des ersten Bildes der Aufzeichnung

> **Beispiele**
>
> nbSnap=3 delay=5 ==> Versand von 3 Aufnahmen im Abstand von 5 Sekunden (Versand wird über das Szenario ausgelöst) movie=1 sendFirstSnap=1 nimmt ein Video auf, bis der Befehl „Aufnahme beenden“ eingegeben wird, der in das Szenario eingefügt werden muss. Das Video wird auf Ihrem Jeedom gespeichert.

# Übertragung der Bewegungserkennung an Jeedom

Wenn Sie eine Kamera mit Bewegungserkennung besitzen und die Daten an Jeedom übertragen möchten, geben Sie folgende URL in Ihre Kamera ein:

``https://#IP_JEEDOM#/core/api/jeeApi.php?apikey=#APIKEY_CAMERA#&plugin=camera&type=event&id=#CMD_ID#&value=#VALUE#``

Bevor Sie einen Befehl vom Typ „Info“ für Ihre Kamera erstellen, müssen Sie natürlich

# Häufig gestellte Fragen

>**Wo befinden sich die Aufzeichnungen?**
>
>Die Aufzeichnungen befinden sich standardmäßig im Verzeichnis „plugins/camera/data/records/*ID\_CAM*“. Bitte beachten Sie, dass dies abweichen kann, wenn Sie Jeedom angewiesen haben, die Aufzeichnungen an einem anderen Ort zu speichern.

>**Die Abhängigkeiten lassen sich nicht installieren?**
>
>Führen Sie über SSH oder unter „Administration“ -> „OS/DB“ -> „System“ folgende Schritte aus: ``dpkg --configure -a``.

>**Welche Voraussetzungen müssen erfüllt sein, damit meine Kamera mit Jeedom kompatibel ist (falls sie nicht in der Kompatibilitätsliste aufgeführt ist)?**
>
> Die einzige Voraussetzung ist, dass die Kamera über eine URL verfügt, die ein Bild zurückgibt (und zwar ein Bild, keinen Videostream).
