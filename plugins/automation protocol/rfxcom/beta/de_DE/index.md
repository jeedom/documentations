# RFXcom-Plugin

Plugin zur Nutzung eines RFXcom-Schlüssels mit Jeedom. Dieses Plugin funktioniert sowohl lokal als auch remote (mit dem Jeedom Link-Plugin).

Das RFXcom-Plugin ermöglicht die Kommunikation mit allen Geräten, die mit dem RFXCOM-USB-Modul kompatibel sind. Zu diesen Geräten gehören unter anderem die folgenden Marken: Oregon, LaCross, Chacon, X10, DI-O, Blyss usw.

# Einrichtung des Plugins

Nach der Installation des Plugins müssen Sie es lediglich aktivieren und den Port auf „auto“ setzen. Nach dem Speichern sollte der Daemon starten. Das Plugin ist bereits standardmäßig konfiguriert; Sie müssen also nichts weiter tun. Sie können diese Konfiguration jedoch ändern. Hier sind die Details zu den Einstellungen:

-   **Abhängigkeiten**: In diesem Bereich wird der Status der Abhängigkeiten angezeigt. Wenn diese nicht in Ordnung sind, können Sie sie entweder manuell starten oder 5 Minuten warten – Jeedom startet sie dann automatisch.
-   **Daemon**: In diesem Bereich wird der Status des Daemons angezeigt. Wenn dieser nicht „OK“ ist, können Sie ihn entweder manuell starten oder 5 Minuten warten – Jeedom startet ihn dann automatisch.
-   **Konfiguration**: In diesem Bereich können Sie die allgemeinen Einstellungen des Plugins konfigurieren.
    -   *Folgende IDs sperren*: Hiermit können Sie Jeedom eine Liste von RFXcom-IDs bereitstellen, damit das System die entsprechenden Geräte nicht anlegt. Die IDs müssen durch Leerzeichen getrennt sein. Beispiel: „1356AD87 DB54AF“.
-   **Daemon**: Konfigurationseinstellungen des Daemons.
    -   *RFXcom-Anschluss*: Der USB-Anschluss, an den Ihre RFXcom-Schnittstelle angeschlossen ist.
        > **Tipp**
>
        > Wenn Sie nicht wissen, welcher USB-Anschluss verwendet wird, können Sie einfach „Auto“ angeben. Beachten Sie jedoch, dass bestimmte Module zu Konflikten mit der automatischen Erkennung (z. B. Téléinfo) führen können und die automatische Auswahl dann nicht funktioniert.

    -   *Übertragungsgeschwindigkeit*: Übertragungsgeschwindigkeit des
RFXcom-Anschluss.

        > **Tipp**
>
        > Behalten Sie die Standardeinstellung bei, es sei denn, Sie verwenden ein älteres Controller-Modell.

    -   \_Interner Socket-Port (gefährliche Änderung: Ermöglicht die Änderung des internen Kommunikationsports des Daemons.
        > **Wichtig**
>
        > Nur ändern, wenn Sie wissen, was Sie tun.

-   *Protokolle*: Hier können die aktiven Protokolle der RFXcom-Schnittstelle ausgewählt werden.

    > **Wichtig**
>
    > Aktivieren Sie nicht alle, da einige untereinander nicht kompatibel sind. Hier ist die Kompatibilitätsmatrix:

Um den Daemon im Debug-Modus zu starten, müssen Sie lediglich in der Log-Konfiguration des Plugins den Debug-Modus aktivieren, die Einstellungen speichern und den Daemon neu starten.

> **Wichtig**
>
> In diesem Modus gibt der Daemon viele Meldungen aus. Sobald das Debugging abgeschlossen ist, darf man nicht vergessen, auf „Neustart“ zu klicken, um den Debug-Modus zu verlassen!!

# Konfiguration der Geräte

Die Konfiguration der RFXcom-Geräte ist über das Menü „Plugins“ und anschließend „Hausautomationsprotokoll“ zugänglich. Hier finden Sie:

-   Eine Schaltfläche zum manuellen Anlegen eines Geräts
-   eine Taste zum Umschalten in den Einbindungsmodus
-   Eine Schaltfläche zum Anzeigen der Plugin-Konfiguration
-   Eine Schaltfläche, die Ihnen den Betriebsstatus all Ihrer RFXcom-Geräte anzeigt
-   Und darunter finden Sie die Liste Ihrer Geräte

Wenn Sie auf eines Ihrer Geräte klicken, gelangen Sie zur Konfigurationsseite Ihres Geräts, die zwei Registerkarten enthält: „Gerät“ und „Befehle“.

-   **Registerkarte „Ausstattung“**:
-   **Name des RFXcom-Geräts**: Name Ihres RFXcom-Geräts
-   **ID**: Die ID Ihres Sensors (nur mit Bedacht ändern)
-   **Aktivieren**: Damit können Sie Ihre Geräte aktivieren
-   **Sichtbar**: Macht es auf dem Dashboard sichtbar
-   **Übergeordnetes Objekt**: Gibt das übergeordnete Objekt an, zu dem das Gerät gehört
-   **Kategorie**: Die Kategorien des Geräts (es kann mehreren Kategorien angehören)
-   **Batterie nicht überprüfen**: Weist Jeedom an, Sie nicht zu benachrichtigen, wenn das Gerät einen Signalrahmen wegen schwacher Batterie sendet (einige Module verarbeiten diese Information nicht korrekt und lösen dadurch Fehlalarme aus)
-   **Maximal zulässige Verzögerung zwischen zwei Nachrichten (Min.)**: Die maximal zulässige Verzögerung zwischen zwei Nachrichten, bevor Jeedom das Gerät als „Timeout“ meldet.
-   **ID abrufen (Batteriewechsel)**: Der RFXcom hat die Besonderheit, dass sich die ID des Sensors beim Batteriewechsel ändert. Jeedom bietet einen Assistenten an, um diesen Vorgang zu vereinfachen. Sie müssen:
    -   Batterie Ihres Sensors austauschen
    -   Warten Sie, bis Jeedom den Sensor erstellt hat, und gehen Sie dann zu dem neu erstellten Sensor.
    -   Drücken Sie die Taste „ID abrufen (Batteriewechsel)“
    -   Wählen Sie im Fenster im Dropdown-Menü den alten Fühler aus,
    -   Bestätigen
-   **Gerät**: Hier können Sie das Modell Ihres Geräts festlegen (dies muss nur bei der manuellen Erstellung eines Geräts konfiguriert werden; bei der automatischen Erstellung füllt Jeedom dieses Feld selbstständig aus)
-   **Erstellungsdatum**: Zeigt das Erstellungsdatum des Geräts an
-   **Kommunikation**: Zeigt das Datum der letzten Kommunikation mit dem Gerät an (kann beispielsweise bei einer Steckdose leer sein)
-   **Batterie**: Akkustand des Geräts
-   **Status**: Status des Geräts (kann beispielsweise „Timeout“ sein)
-   **Registerkarte „Befehle“**:
  -   Der auf dem Dashboard angezeigte Name
  -   Typ und Untertyp
  -   den Schlüssel der Information, wenn es sich um eine Information handelt, oder den zu sendenden Hexadezimalcode, wenn es sich um eine Aktion handelt. Über die Konfigurationen lassen sich diese Felder automatisch ausfüllen (dazu muss das Gerät angelegt, die Konfiguration ausgewählt und anschließend gespeichert werden)
  -   Die Gruppe ermöglicht eine einfache Verwaltung von Geräten, die das Gruppenkonzept unterstützen. Sie ersetzt das Tag \#GROUP\# in der Hexadezimalzeichenfolge bei der Ausführung des Befehls
  -   „Wert der Statusrückmeldung“ und „Dauer bis zur Statusrückmeldung“: Damit kann Jeedom mitgeteilt werden, dass der Wert nach einer Änderung der Information Y bzw. X Minuten nach der Änderung wieder auf den ursprünglichen Wert zurückgesetzt werden soll. Beispiel: Bei einem Präsenzmelder, der nur bei Erkennung einer Präsenz ein Signal sendet, ist es sinnvoll, beispielsweise den Wert auf 0 und die Dauer auf 4 zu setzen, damit Jeedom 4 Minuten nach einer Bewegungserkennung (und sofern seitdem keine neue Erkennung stattgefunden hat) den Wert der Information wieder auf 0 zurücksetzt (keine Bewegung mehr erkannt).
  -   Protokollieren: Ermöglicht die Protokollierung der Daten
  -   Anzeigen: Ermöglicht die Anzeige der Daten auf dem Dashboard
  -   Ereignis: Bei RFXcom muss dieses Kästchen immer angekreuzt sein, da ein RFXcom-Modul nicht abgefragt werden kann
  -   Einheit: Dateneinheit (kann leer sein)
  -   min/max: Datengrenzen (können leer sein)
  -   Erweiterte Konfiguration (kleine Zahnräder): Ermöglicht die Anzeige der erweiterten Konfiguration der Steuerung (Protokollierungsmethode, Widget…​)
  -   Testen: Ermöglicht das Testen des Befehls
  -   Löschen (Minuszeichen): Zum Löschen des Befehls

# Bedienung der RFXcom-Geräte

Oben auf Ihrer Konfigurationsseite für das Gerät befinden sich drei Schaltflächen, mit denen Sie bestimmte Optionen einstellen können:

-   Duplizieren: Ermöglicht das Duplizieren des Geräts
-   Erweiterte Konfiguration: Das Prinzip ist dasselbe wie bei den Befehlen; hiermit lässt sich das Gerät erweiterte Konfigurationen vornehmen.
-   Löschen: Löscht Ihr Gerät
-   Speichern: Speichert Ihre Geräte und eventuell vorgenommene Änderungen

# Einbindung eines RFXcom-Geräts

Das Hinzufügen eines RFXcom-Geräts ist ganz einfach: Sie müssen lediglich in den Einbindungsmodus wechseln und warten, bis das Gerät eine Nachricht sendet. Sobald dies geschehen ist, meldet Jeedom, dass ein neues Gerät eingebunden wurde, und legt automatisch einen Eintrag dafür an.

## Kompatibilität

Hier finden Sie [hier](https://compatibility.jeedom.com/index.php?v=d&p=home&plugin=rfxcom) Liste der mit dem Plugin kompatiblen Module

# Steckdose hinzufügen

Diese Vorgehensweise gilt für Steckdosen, Leuchtenempfänger usw. Gehen Sie im Menü auf „Plugins“, dann auf „Hausautomationsprotokoll“ und schließlich auf „RFXcom“.

Klicken Sie auf „Hinzufügen“, um ein Modul hinzuzufügen, benennen Sie Ihr Modul und klicken Sie auf „OK“.

Wählen Sie unter „Geräte“ die Option „Steckdose – Standard“ aus und klicken Sie anschließend auf „Speichern“.

-   Gehen Sie auf die Registerkarte „Befehle“
-   Versetzen Sie Ihr Modul/Ihre Steckdose in den Lernmodus. (Klicken Sie auf die Lern-Taste Ihres Moduls/Ihrer Steckdose. Einige Steckdosen verfügen nicht über eine Taste; in diesem Fall ziehen Sie einfach den Stecker, stecken Sie ihn wieder ein, und in den ersten 3 Sekunden nach dem Einstecken befindet sich die Steckdose im Lernmodus.)
-   Klicken Sie bei einem Befehl auf „Testen“.
-   Wenn die Verbindung erfolgreich hergestellt wurde, können Sie auf „Speichern“ klicken; andernfalls können Sie diesen Schritt wiederholen.

Ihr Modul/Ihre Steckdose ist nun mit JEEDOM verbunden. Denken Sie daran, es zu aktivieren und sichtbar zu machen, damit es im Dashboard angezeigt wird.

# Eine Somfy-Jalousie hinzufügen

Seit der Veröffentlichung des neuen RFXcom-Moduls RFXtrx433E ist es nun möglich, Somfy-RTS-Geräte (RFY/RFU) über Jeedom zu steuern. (Jeedom unterstützt dieses Modul über das RFXcom-Plugin.)

Um ein neues Gerät hinzuzufügen, gehen Sie zum Menü „Plugins“ &gt; „Hausautomationsprotokoll“ &gt; „RFXcom“

Klicken Sie auf die Schaltfläche „+ Hinzufügen“ und geben Sie Ihrem Gerät einen Namen. Beispiel: „Veranda-Rollladen“.

Gehen Sie zur neu erstellten Peripherie und wählen Sie im Dropdown-Menü „Ausstattung“ für ein Velux-Fenster „0x1A: Somfy RTS Velux“ oder für alle anderen RTS-Antriebstypen „0x1A: Somfy RTS Motor“ aus. Legen Sie bei Bedarf ein übergeordnetes Objekt und eine Kategorie fest und klicken Sie anschließend auf „Speichern“.

Die zur Steuerung des Rollladens erforderlichen Befehle werden automatisch generiert. Nun müssen Sie den Rollladen nur noch mit diesem Jeedom-Gerät koppeln. Drücken Sie dazu die Kopplungstaste auf der Fernbedienung des Rollladens, den Sie steuern möchten, 2 bis 3 Sekunden lang, bis der Rollladen eine leichte Hin- und Herbewegung ausführt.

Sobald der Rollladen signalisiert hat, dass er auf den Befehl zum Koppeln wartet, klicken Sie in Jeedom auf die Schaltfläche „Testen“, die dem Befehl „Programm“ entspricht.

Um zu überprüfen, ob der neue Befehl gelernt wurde, führt der Rollladen nun erneut eine kurze Hin- und Rückbewegung durch.

Um die Funktion sofort zu testen, können Sie auf die Schaltflächen „Testen“ klicken, die den Befehlen „Hoch“, „Runter“ und „Stopp“ entsprechen. Die Schaltfläche „My“ entspricht dem Befehl „Stopp“.

Aktivieren Sie das Gerät und machen Sie es sichtbar, indem Sie die entsprechenden Kontrollkästchen aktivieren, damit Sie es im Dashboard anzeigen und nutzen können.

Sie können Ihren Somfy RTS-Rollladen nun über Jeedom steuern.

# Häufig gestellte Fragen

>**Eine chinesische RFXCOM-Fernbedienung simulieren/erkennen (undecoded).**
>
>   **Programmierung von chinesischen Fernbedienungen mit Code in Jeedom**
>
>Im RFXCom-Plugin → Verwaltung der RFXCom-Protokolle:
>
>-   „Undecoded“ NICHT ankreuzen
>-   Lightning4 ankreuzen
>
>So rufen Sie die Codes der Fernbedienung ab: Stellen Sie die Protokollstufe auf „Debug“ und starten Sie den Daemon neu. Rufen Sie anschließend unter „Analyse“ -> „Protokoll“ und dann „rfxcom“ die IDs ab, indem Sie auf die
>Tasten der Fernbedienungen, die wie folgt aussehen: Meldung: 0913004C410A24015970, Subtyp = ARC, ID = 400A24 …​ Beispiel „Meldungen“
>einer Fernbedienung mit 4 Tasten: 0913006D410A21015E70 0913006E410A22015970 0913006F410A24015970 09130070410A28015970
>
>Um das Drücken der Taste (Senden) zu simulieren, muss ein Gerät vom Typ „Lightning4 (13) Standard“ ausgewählt werden. Anschließend fügen Sie einen Befehl vom Typ „Aktion / Standard“ hinzu und geben den Wert „Message“ in die Software-ID ein (Typ 0913006D410A21015E70). Mit der Schaltfläche „Testen“ können Sie die ordnungsgemäße Funktion überprüfen.
>
>Für den Empfang muss unbedingt der von Jeedom automatisch generierte Befehl (einer pro Taste) mit dem Wert Id = 400A24 im Feld „ID“ oben links verwendet werden, wobei ein Gerät vom Typ „Lightning4 (13) Defaut“ ausgewählt werden muss. Es handelt sich um die Information „Pulse“, die bei jedem Tastendruck auf der Fernbedienung empfangen wird und somit das Auslösen von Ereignissen in Jeedom ermöglicht.

>**Chinesisches Relaismodul ak-rk01-12, gesteuert über Jeedom**
>
>Für die direkte Relaissteuerung über Jeedom: Setzen Sie den Jumper auf Position 1-2 (auf der Seite der roten LED und der 3 Klemmen), um den Latch-Modus mit getrennten Ein- und Ausschaltbefehlen zu aktivieren. Erstellen Sie in Jeedom einen ON-Befehl mit dem Wert 09130038410B20015C70 (wichtig ist dabei die Zeichenfolge in der Mitte: 410B20 für ON und 410B21 für OFF). Es ist möglich, die Codes mit den ersten vier Buchstaben „410B“ zu variieren, wobei jedoch die Endungen „20“ und „21“ für die Befehle „EIN“ und „AUS“ beibehalten werden müssen. Man kann auch den Jumper auf Position 2-3 setzen und nur den ersten Befehl verwenden, um den Zustand „EIN/AUS“ bei jeder Übermittlung des Befehls umzukehren.

>**Ich kann den USB-Anschluss des rfxcom nicht finden**
>
>Stellen Sie sicher, dass Sie brltty noch nicht installiert haben (`sudo apt-get remove brltty` (um es zu löschen)


>**Nach einigen Stunden/Tagen erhalte ich keine Aktualisierungen mehr von meinen Sensoren; ein Neustart des Daemons behebt das Problem**
>
>Überprüfen Sie Ihr USB-Kabel (ein defektes USB-Kabel führt oft zu solchen Problemen; es sollte auch nicht zu lang sein) und überprüfen Sie außerdem Ihr Netzteil. Die Verwendung eines USB-Hubs wird dringend empfohlen.

>**Ich erhalte eine Meldung, dass der Port nicht existiert**
>
>Stellen Sie sicher, dass der Port korrekt konfiguriert ist und dass die Konfiguration gespeichert wurde (Sie müssen die Änderungen speichern, da sie sonst nicht übernommen werden).

>**Meine Sensoren werden nicht erkannt**
>
>Stellen Sie sicher, dass das Kontrollkästchen für die automatische Erstellung der Geräte aktiviert ist. Überprüfen Sie, ob der Daemon ordnungsgemäß gestartet wurde. Es ist auch möglich, den Daemon im Debug-Modus neu zu starten, um zu überprüfen, ob er die Nachrichten der Sensoren korrekt empfängt. Vergewissern Sie sich außerdem, dass die richtigen Protokolle aktiviert sind (achten Sie darauf, nicht zu viele zu aktivieren, da es sonst ebenfalls nicht funktionieren wird).

>**Beim Start im Debug-Modus erhalte ich die Meldung: „can not bind socket address“ oder „Cannot assign requested address“**
>
>Dies liegt wahrscheinlich an einer falsch konfigurierten IP-Adresse im Menü „Allgemein/Verwaltung/Konfiguration“, Abschnitt „Netzwerkkonfiguration“, dann „Interner Zugriff“ und „URL- oder IP-Adresse“.

>**Der Daemon lässt sich nicht starten**
>
>Versuchen Sie, den Daemon im Debug-Modus zu starten, um den Fehler zu sehen.

>**Warum ist die Zuordnung einer Steckdose bei Jeedom komplexer als bei anderen Hausautomationslösungen?**
>
>Bei anderen Hausautomationslösungen reicht es oft aus, einfach auf die Tasten der Fernbedienung zu drücken, um die Steckdose zu steuern, die die Fernbedienung steuert. Warum ist das bei Jeedom nicht der Fall?
>
>Jeedom trennt die Fernbedienung von der Steckdose. Bei der bisherigen Methode müssen Ihre Tasten die Steckdose steuern, und wenn Sie die Verknüpfung zwischen der Steckdose und der Fernbedienung aufheben, kann die Hausautomationslösung die Steckdose nicht mehr steuern.
>
>Bei Jeedom ist das anders: Die Verknüpfung ist zwar komplexer, aber es ist nicht mehr erforderlich, dass die Fernbedienung über X Tasten verfügt, die ausschließlich für die Steuerung der Steckdose reserviert sind. Diese Tasten können zur Steuerung einer Steckdosengruppe verwendet werden, die verschiedene Technologien kombiniert (zum Beispiel Z-Wave, Enocean und RFXcom).

>**Meine DIO-Buchse lässt sich nicht mit Jeedom koppeln**
>
>Dies tritt in der Regel auf, wenn der interne Speicher der Steckdose voll ist. Um den Speicher der DIO/Chacon-Steckdosen (sie akzeptieren nicht mehr als 3 verschiedene Codes) unter Jeedom zu löschen, muss ein „Reset“-Befehl mit dem Wert 0B110006\#ID\#09030070 erstellt werden. In diesem Moment blinkt die rote LED zweimal, und die Steckdose kann eine neue Kopplung mit Jeedom akzeptieren.

>**Die Batterie meiner Fühler lädt sich nicht richtig auf**
>
>Überprüfen Sie, ob Ihr Gerät tatsächlich über einen Befehl für die Batterie mit der Logical-ID „Batterie“ verfügt.

>**Ich erhalte die Fehlermeldung [Errno 5] Eingabe-/Ausgabefehler**
>
>Dieser Fehler ist leider hardwarebedingt (Kommunikationsproblem mit dem RFXcom). Oft liegt dies an einem Problem mit der Stromversorgung oder dem USB-Kabel. Sie können daher versuchen, das USB-Kabel auszutauschen und/oder einen USB-Hub mit eigener Stromversorgung zu verwenden.

>**Ich schaffe es nicht, bestimmte Sensoren erkennen zu lassen, obwohl ich das richtige Protokoll aktiviert habe**
>
> Überprüfen Sie, ob die Firmware auf dem neuesten Stand ist. Sollte das Problem weiterhin bestehen, müssen Sie den Test mit dem rfxmng durchführen.

>**Ich erhalte die Fehlermeldung „Timeout waiting status“**
>
> Dies tritt in der Regel in zwei Fällen auf:
>- Ihr RFXCOM-Modul ist nicht auf dem neuesten Stand, siehe [hier](http://www.rfxcom.com/epages/78165469.sf/nl_NL/?ObjectPath=/Shops/78165469/Categories/Downloads)
>- Sie haben das RFXCOM-Plugin ausgewählt, obwohl Sie einen RFPLAYER haben. Sie müssen daher das RFPLAYER-Plugin auswählen.

>**Ich habe Probleme mit der Datenübertragung der Sensoren, und die einzige Lösung ist, das gesamte System neu zu starten**
>
> Mithilfe von Windows und dem RFXManager muss in der RFXCom-Datei festlegt werden, ob die verschiedenen Protokolle aktiviert werden sollen oder nicht.
