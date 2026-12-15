# Plugin zur Rollladensteuerung

Mit dem Plugin **Fensterladen-Steuerung** können Sie die automatische Positionierung Ihrer Fensterläden ganz einfach anhand des Sonnenhöhenwinkels und des Sonnenazimuts sowie weiterer von Ihnen gewählter Bedingungen steuern. Alle Berechnungen werden direkt vom Plugin durchgeführt, ohne dass eine Internetverbindung erforderlich ist.

Bei richtiger Anwendung kann dieses Plugin alle Szenarien zum Öffnen, Schließen oder Positionieren Ihrer Rollläden ersetzen. Ein Anwendungsbeispiel finden Sie unter [Dieser Blogbeitrag wurde von Loïc verfasst](https://blog.jeedom.com/5543-gestion-de-mes-volets/).

>**WICHTIG**
>
>Das Plugin **Fensterladen-Steuerung** funktioniert nur mit Geräten, die über **eine Aktions-/Schieberegler-Steuerung** verfügen, mit der **der Fensterladen auf einen bestimmten Prozentsatz der Öffnungs- bzw. Schließposition eingestellt werden kann**. Wenn sich Ihr Fensterladen nur vollständig öffnen oder schließen lässt, kann das Plugin nicht verwendet werden.

# Konfiguration

Das Plugin **Fensterladen-Steuerung** muss nach der Installation lediglich aktiviert werden und erfordert keine weitere Konfiguration.

## Konfiguration der Rollläden

Um auf die verschiedenen Funktionen der **Fensterladen-Steuerung** zuzugreifen, gehen Sie zum Menü **Plugins → Automatisierung → Fensterladen-Steuerung**.

>**INFORMATION**
>   
>Mit der Schaltfläche **+ Hinzufügen** können Sie einen neuen Fensterladen hinzufügen, der automatisiert werden soll.

Die gesamte Konfiguration der Automatisierung jedes Rollladens erfolgt über die erste Registerkarte des Geräts:

- **Name des Rollladens**: Name des Geräts.
- **Übergeordnetes Objekt**: Gibt das übergeordnete Objekt an, zu dem das Gerät gehört.
- **Kategorie**: Hier können Sie die Kategorie des Geräts auswählen.
- **Optionen**:
    - **Aktivieren**: Damit wird das Gerät aktiviert.
    - **Sichtbar**: Macht das Gerät sichtbar.

Im folgenden Abschnitt können wir die Automatisierungs-Engine selbst konfigurieren:

- **Bedingung für die Überprüfung**: Bedingung, die erfüllt sein muss, damit die automatische Steuerung aktiviert wird. Ist diese Bedingung nicht erfüllt, ändert das Plugin die Position des Rollladens nicht *(Standardwert leer = immer aktiv)*.
- **Prüfintervall**: Häufigkeit der Überprüfung von Ausnahmen und Positionierungsbedingungen.
- **Die Kontrolle zurückgewinnen**: Legen Sie fest, ob das automatische Steuerungssystem die Position des Rollladens ändern darf, wenn dieser manuell betätigt wurde.
>*Beispiel: Das System schließt den Rollladen, und Sie öffnen ihn einige Minuten später manuell. In diesem Fall erfolgt die automatische Steuerung nur, wenn **Manuelle Steuerung übernehmen** auf „**Ja**“ eingestellt ist, die Wartezeit für die manuelle Übernahme überschritten ist oder der Befehl **Steuerung übernehmen** ausgelöst wird.*

- **Bei Moduswechsel fortsetzen**: Aktivieren Sie das Kontrollkästchen, um bei einem Moduswechsel die automatische Steuerung fortzusetzen.
- **Sofortige Aktion mit Priorität**: Aktivieren Sie das Kontrollkästchen, damit Ausnahmen mit sofortiger Aktion unabhängig von anderen Bedingungen ausgeführt werden, auch im Falle einer Aussetzung.

>**WICHTIG**
>
>Die hier erwähnten „Modi“ beziehen sich auf die Modi, die auf der Registerkarte **Steuerung** jedes Geräts des Plugins **Fensterladen-Steuerung** definiert sind, und beziehen sich in keinem Fall auf eventuelle Modi des Plugins **Modus**.

Anschließend müssen die Koordinaten des Gebäudes angegeben werden, um die Position der Sonne berechnen zu können:

- **Allgemeine Konfiguration verwenden**: Aktivieren Sie das Kontrollkästchen, um die in der allgemeinen Konfiguration von Jeedom angegebenen Daten zu verwenden.

oder

- **Breitengrad**: Der Breitengrad des Gebäudes oder des Rollladens.
- **Längengrad**: Der Längengrad des Gebäudes oder des Rollladens.
- **Höhe**: Die Höhe des Gebäudes oder des Rollladens.

Nun müssen Sie nur noch die Informationen zur Steuerung des Rollladens eingeben:

- **Prozentwerte für Schließen/Öffnen**: Geben Sie den minimalen Prozentsatz für das Schließen *(in der Regel 0)* und den maximalen Prozentsatz für das Öffnen *(in der Regel 99 oder 100)* an.
- **Bewegungsdauer**: Maximale Zeit in Sekunden, die für eine vollständige Öffnungs- oder Schließbewegung benötigt wird.
- **Statusbefehl**: Geben Sie den Info-/Zahlenbefehl ein, der die aktuelle Position des Rollladens angibt.
- **Positionssteuerung**: Geben Sie den Befehl „Aktion/Schieberegler“ ein, mit dem der Rollladen positioniert werden kann.
- **Aktualisierungsbefehl**: Geben Sie den Aktionsbefehl ein, mit dem die Position des Rollladens aktualisiert werden kann *(optional)*.
- **Standardaktion**: Aktion, die standardmäßig ausgeführt wird, wenn keine Ausnahme vorliegt und keine Position gültig ist.

![Konfiguration](../images/sunshutter_eqLogicConfig.png)

# Ausnahmen

Auf dieser Registerkarte können Sie spezifische Regeln festlegen, die als Ausnahme zu den Bedingungen bezüglich des Sonnenstands auf der nächsten Registerkarte gelten. Die Regeln werden nacheinander überprüft; die automatische Steuerungs-Engine stoppt bei der ersten gültigen Regel und bringt den Rollladen in die angegebene Position.

- **Bedingung**: Die Bedingung, die erfüllt sein muss, damit die Regel gültig ist *(optional)*.
- **Modus**: Wenn angegeben, gilt die Bedingung nur, wenn sich der Rollladen derzeit im angegebenen Modus befindet. Es können mehrere Modi angegeben werden, die durch Kommas getrennt werden *(optional)*.
- **Sofortige Ausnahme**: Aktivieren Sie das Kontrollkästchen, damit die Regel sofort ausgeführt wird, sobald die Bedingung erfüllt ist. Achtung: Dies funktioniert nur bei einer Statusänderung von Befehlen. Wenn Sie beispielsweise `#hour# == 1022` Die direkte Ausnahme funktioniert nicht. Das Gleiche gilt für Variablen.
- **Aussetzen**: Aktivieren Sie das Kontrollkästchen, um die automatische Verwaltung auszusetzen, solange die Regel gültig ist.
- **Position**: Die gewünschte Position in Prozent, sofern die Regel gültig ist *(leer = keine Aktion)*.
- **Bezeichnung**: Bezeichnung, die mit der Validierung der Ausnahmeregel verknüpft ist *(optional)*.

![Ausnahmen](../images/sunshutter_exceptions.png)

# Positionierung

In diesem Reiter können Sie die Positionierung des Rollladens automatisch entsprechend dem Sonnenstand steuern.

- **Bedingung**: Eine Bedingung, die zusätzlich zur Position erfüllt sein muss, damit die Positionierung des Rollladens bestätigt wird *(optional)*.
- **Azimut**: Geben Sie die Azimutwerte der Sonne in Grad an, zwischen denen die Bedingung gültig sein soll.
- **Höhe**: Geben Sie die Sonnenhöhen in Grad an, zwischen denen die Bedingung gültig sein soll.
- **Position**: Die gewünschte Position in Prozent, sofern die Positionsbedingungen (und gegebenenfalls zusätzliche Bedingungen) erfüllt sind.
- **Kennzeichnung**: Kennzeichnung im Zusammenhang mit der Überprüfung der Positionierungsbedingung *(optional)*.

![Bedingungen](../images/sunshutter_conditions.png)

>**TIPP**
>
>Die Website [suncalc.org](https://www.suncalc.org){:target="\_blank"} ermöglicht es Ihnen, nach Eingabe Ihrer Adresse den Stand der Sonne sowie den Azimut- und Elevationswinkel je nach Tageszeit anzuzeigen *(ziehen Sie einfach die kleine Sonne oben verschieben)*.

# Programmierung

Diese Registerkarte wird nur angezeigt, wenn das Plugin **Agenda** auf Ihrem Jeedom installiert ist. Sie listet die Zeitpläne des Plugins **Agenda** auf, die die automatische Steuerung dieses Bereichs beeinflussen, um beispielsweise während der Mittagsschlafzeit eines Kindes eine manuelle Unterbrechung und Wiederaufnahme zu planen.

# Steuerungen

Über diese letzte Registerkarte gelangen Sie zur Liste der Befehle und können Modi für die automatische Steuerung des Rollladens festlegen bzw. löschen:

- **Sonnenazimut**: Aktueller Azimutwinkel der Sonne.
- **Sonnenhöhe**: Aktueller Elevationswinkel der Sonne.
- **Aktualisieren**: Erzwingt die Aktualisierung der Befehle **Sonnenazimut** und **Sonnenelevation**.
>Natürlich ist es möglich, die Werte der Befehle **Sonnenazimut** und **Sonnenelevation** an anderer Stelle in Jeedom zu verwenden.

- **Verwaltungsstatus**: Aktueller Status der automatischen Verwaltung im Binärformat *(0 = ausgesetzt / 1 = aktiv)*.
- **Aktion erzwingen**: Erzwingt die Berechnung der Rollladenposition anhand des Sonnenstands und der Ausnahmen und wendet die Positionierung unabhängig vom Status der automatischen Steuerung *(ausgesetzt oder nicht)* an.
- **Letzte Position**: Letzte vom Plugin an den Rollladen angeforderte Position.
- **Kennzeichnung**: Kennzeichnung, die einer Ausnahme oder einer gültigen Positionierungsbedingung entspricht.
- **Anhalten**: Hält die automatische Steuerung des Rollladens an.
- **Aussetzen (Bezeichnung)**: Aktueller Status der Aussetzung der automatischen Rollladensteuerung *(Keine / Manuell / Auto)*.
- **Neustart**: Erzwingt den Neustart der automatischen Steuerung.
>Diesen Befehl müssen Sie ausführen, um wieder in den automatischen Modus zu wechseln, wenn Sie die Position Ihres Rollladens manuell verändert und die Option **Manuell übernehmen** auf „**Nein**“ eingestellt haben.

- **Modus**: Aktueller Modus des Rollladens.

Mit der blauen Schaltfläche **Modus hinzufügen** können Sie einen neuen Befehl hinzufügen, dessen Name ab dem Zeitpunkt der Ausführung dem aktuellen Modus entspricht.

>**TIPP**
>
>Sie können beispielsweise einen **Tag**-Modus und einen **Nacht**-Modus festlegen und das Öffnen und Schließen Ihres Rollladens entsprechend diesen beiden Modi einstellen.

# Gesundheit

Das Plugin **Fensterladen-Steuerung** verfügt auf der Übersichtsseite der Geräte über ein Fenster **Status**, in dem die Konfigurationen der einzelnen automatischen Steuerungen auf einen Blick eingesehen werden können.

# Panel

Das Plugin verfügt außerdem über ein Verwaltungsfenster, das sowohl in der Desktop- als auch in der mobilen Version verfügbar ist. Um es zu aktivieren, gehen Sie einfach zu **Plugins → Plugin-Verwaltung**, klicken Sie auf das Plugin **Fensterladen-Verwaltung** und aktivieren Sie die Kontrollkästchen, um die Fenster ganz unten rechts anzuzeigen.
