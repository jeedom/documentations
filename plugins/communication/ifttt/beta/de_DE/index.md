# IFTTT Plugin

Mit diesem Plugin können Sie ein Ereignis an IFTTT senden.

# Plugin Konfiguration

Nach dem Herunterladen des Plugins müssen Sie es lediglich aktivieren; es sind keine weiteren Einstellungen erforderlich.

![ifttt7](../images/ifttt7.PNG)

# Gerätekonfiguration

Die Konfiguration der IFTTT-Geräte ist über das Plugins-Menü zugänglich:

![ifttt8](../images/ifttt8.PNG)

So sieht die Seite des IFTTT-Plugins aus (*mit bereits einem Gerät*):

![ifttt9](../images/ifttt9.PNG)

Sobald Sie auf einen davon klicken, erhalten Sie:

![ifttt10](../images/ifttt10.PNG)

Hier finden Sie alle Einstellungen für Ihre Geräte:

-   **Gerätename**: Name Ihres IFTTT-Geräts.
-   **Aktivieren**: Damit können Sie Ihre Geräte aktivieren.
-   **Sichtbar**: Macht es auf dem Dashboard sichtbar.
-   **Schlüssel**: IFTTT-Schlüssel, den Sie in den Einstellungen des Webhooks-Dienstes finden (der Channel Maker ersetzt).

Nachfolgend finden Sie die Konfiguration der Befehle:

-   **Name**: Name des Befehls.
-   **Typ**: Art der Steuerung.
-   **Ereignis**: Name des in IFTTT konfigurierten Ereignisses.
-   **Wert**: An IFTTT zu sendender Wert. Je nach Untertyp gibt es drei mögliche Unterscheidungen; Sie können folgende Tags verwenden: ``#color#, #slider#, #message#, #title#``.
-   **Erweiterte Einstellungen** *(kleine Zahnräder)*: Hier können Sie die erweiterten Einstellungen der Steuerung anzeigen (Protokollierungsmethode, Widget…).
-   **Testen**: Ermöglicht das Testen des Befehls.
-   **Löschen** *(Minuszeichen)*: Damit kann der Befehl gelöscht werden.

# Ein IFTTT-Konto erstellen

Erstellen Sie ein Konto bei IFTTT, falls Sie dies noch nicht getan haben, indem Sie auf [IFTTT](https://ifttt.com) :

![ifttt1](../images/ifttt1.png)

Geben Sie Ihre E-Mail-Adresse und anschließend Ihren Benutzernamen ein und lassen Sie ein Konto erstellen:

![ifttt2](../images/ifttt2.PNG)

Ein kurzer Leitfaden erklärt Ihnen die Möglichkeiten. Wenn Sie diesen durchgelesen haben, klicken Sie oben rechts auf **Search**:

![ifttt3](../images/ifttt3.PNG)

Geben Sie dann im Suchfeld „Webhooks“ ein und klicken Sie auf „Webhooks“:

![ifttt4](../images/ifttt4.PNG)

Dann auf **Verbinden**:

![ifttt5](../images/ifttt5.png)

Auf dieser Seite müssen Sie Ihren Schlüssel abrufen:

![ifttt6](../images/ifttt6.png)

Dieser Schlüssel muss in das Feld **Schlüssel** Ihres Geräts unter Jeedom eingegeben werden:

![ifttt11](../images/ifttt11.PNG)

# Erstellen Ihres ersten „Applets“

Das geht ganz einfach: Klicken Sie in IFTTT auf **„My applets“** und dann auf **„New applet“**:

![ifttt12](../images/ifttt12.png)

Klicken Sie anschließend auf **„Create a Recipe“**:

![ifttt13](../images/ifttt13.PNG)

Klicken Sie auf **+this**:

![ifttt14](../images/ifttt14.png)

Suchen Sie anschließend nach „Webhooks“ und klicken Sie darauf:

![ifttt15](../images/ifttt15.png)

Klicken Sie auf **Make a web request**:

![ifttt16](../images/ifttt16.png)

Geben Sie Ihrem „Event“ einen Namen. Achtung: Dieser muss mit dem Namen des Events im Jeedom-Befehl übereinstimmen, merken Sie ihn sich daher gut.
Bestätigen Sie durch Klicken auf **„Create trigger“**:

![ifttt17](../images/ifttt17.png)

Klicken Sie anschließend auf **+that**:

![ifttt18](../images/ifttt18.png)

Nun liegt es an Ihnen. In diesem Beispiel werde ich eine Benachrichtigung an mein Smartphone senden (dazu muss zuvor die IFTTT-App darauf installiert worden sein). Ich klicke also auf **Benachrichtigungen**:

![ifttt19](../images/ifttt19.png)

Bestätigen Sie durch Klicken auf **„Send a notification“** (kann je nach Kanal unterschiedlich sein):

![ifttt20](../images/ifttt20.png)

Anschließend muss die Benachrichtigungsmeldung verfasst werden. Dazu stehen folgende Tags (Bestandteile) zur Verfügung:

-   **EventName**: Name des Ereignisses, hier „weather“.
-   **Value1**: Wert 1, der an den Kanal gesendet wird; dies wird über den Befehl in Jeedom konfiguriert.
-   **Value2**: Der Wert 2 wird an den Kanal gesendet; dies wird über den Befehl in Jeedom konfiguriert.
-   **Value3**: Der Wert 3 wird an den Kanal gesendet; dies wird über den Befehl in Jeedom konfiguriert.
-   **OccurredAt**: Datum des Vorfalls.

So sieht das hier aus (ich möchte eine Benachrichtigung über das aktuelle Wetter bei mir zu Hause erhalten), bestätigen Sie durch Klicken auf **Create Action**:

![ifttt21](../images/ifttt21.png)

Geben Sie Ihrem Applet (Rezept) einen Namen und bestätigen Sie durch Klicken auf **Create Recipe**:

![ifttt22](../images/ifttt22.PNG)

So, Sie haben nun Ihr „Applet“ auf der IFTTT-Seite erstellt:

![ifttt23](../images/ifttt23.PNG)

Jetzt muss nur noch der Befehl auf der Jeedom-Seite erstellt werden, das ist ganz einfach:

![ifttt24](../images/ifttt24.PNG)

Nichts Besonderes, man muss lediglich den Namen des IFTTT-Ereignisses in Jeedom eingeben und anschließend die Werte festlegen, die an IFTTT übergeben werden sollen. In unserem Beispiel sind das die Wetterbedingungen in der Zutat ``value1``.

> **TIPP**
>
> Was Jeedom betrifft, können Sie beispielsweise bei einem Befehl vom Subtyp „Nachricht“ das Tag ``#message#`` in einem oder mehreren „Wert“-Feldern. Auf diese Weise wird in Ihrem Szenario der Wert der Nachricht an IFTTT übermittelt. Das Gleiche ist möglich mit ``#title#``, ``#color#`` oder ``#slider#``.

# Übertragung von Informationen von IFTTT an Jeedom

Es ist auch möglich, den umgekehrten Weg zu gehen, d. h. Informationen von IFTTT an Jeedom zu senden.
So geht’s, wenn Sie beispielsweise eine Benachrichtigung senden möchten, sobald das Telefon einen bestimmten Bereich betritt. Als Erstes müssen Sie ein neues Applet erstellen:

![ifttt25](../images/ifttt25.png)

Klicken Sie anschließend auf **+this**:

![ifttt26](../images/ifttt26.png)

Wählen Sie **Standort** aus:

![ifttt27](../images/ifttt27.png)

Wählen Sie Ihren Auslöser (hier nehme ich als Beispiel das Betreten eines Bereichs):

![ifttt28](../images/ifttt28.png)

Markieren Sie Ihren Bereich und klicken Sie dann auf **„Create Trigger“**:

![ifttt29](../images/ifttt29.png)

Klicken Sie auf **+that**:

![ifttt30](../images/ifttt30.png)

Suchen Sie nach „Webhooks“ und klicken Sie darauf:

![ifttt31](../images/ifttt31.png)

Klicken Sie auf **Make a web request**:

![ifttt32](../images/ifttt32.png)

Erstellen Sie auf der Jeedom-Seite in Ihrem IFTTT-Setup einen Befehl vom Typ „Info/Sonstiges“ (oder „Binär“, wenn Sie nur wissen möchten, ob Sie sich im Bereich befinden), und zwar wie folgt:

![ifttt33](../images/ifttt33.PNG)

Sehr wichtig: Die Bestell-ID notieren (hier ``5369``).

Anschließend kehren wir zu IFTTT zurück und geben in unseren Webhooks die aufzurufende URL ein. Dies ist der komplizierteste Schritt: die URL für den externen Zugriff zu finden:

-   Wenn Sie das Jeedom-DNS verwenden, lautet die Einstellung: ``https://XXXXX.dns.jeedom.com/core/api/jeeApi.php?apikey=\#APIKEY\#&type=ifttt&id=\#IDCMD\#&value=\#VALEUR\#``.
Achtung: Wenn Sie eine Adresse mit „/jeedom“ haben, denken Sie bitte daran, diese vor „/core“ hinzuzufügen.
-   Sie haben Ihren eigenen DNS, daher hat die URL folgende Form: ``http://\#VOTRE\_DNS\#/core/api/jeeApi.php?apikey=\#APIKEY\#&type=ifttt&id=\#IDCMD\#&value=\#VALEUR\#``.
Achtung, wenn Sie eine Adresse in / jeedom haben, müssen Sie daran denken, diese vor dem / core hinzuzufügen

Denken Sie daran, Folgendes unbedingt zu ersetzen:

-   ``#APIKEY#`` : über Ihren JEEDOM-API-Schlüssel (zu finden unter „Einstellungen“ → „System“ → „Konfiguration“ → „API“).
-   ``#IDCMD#`` : anhand der ID Ihrer zuvor erstellten Bestellung.
-   ``#VALEUR#`` : durch den Wert, den Sie Ihrer Bestellung zuweisen möchten. Bitte beachten Sie, dass Leerzeichen hier durch %20 ersetzt werden müssen (und Sonderzeichen sollten vermieden werden – Beispiel: ``Hors%20zone``).

So sieht das Ergebnis aus:

![ifttt34](../images/ifttt34.png)

Denken Sie daran, die Methode auf „Get“ zu setzen, und klicken Sie dann auf **„Create Action“**.

Geben Sie Ihrem Applet einen Namen und klicken Sie dann auf **„Create action“**. Und schon wird Jeedom benachrichtigt, sobald Sie den Bereich betreten.

> **WICHTIG**
>
> Sie müssen auch ein Rezept erstellen, um das Gebiet zu verlassen, sonst tut Jeedom dies nicht
> wird beim Verlassen des Bereichs nicht benachrichtigt.

> **HINWEIS**
>
> Um die URL des Webhooks auf IFTTT abzurufen, muss man folgende Schritte ausführen: [hier](https://ifttt.com/maker_webhooks) und dann auf „Dokumentation“ klicken
