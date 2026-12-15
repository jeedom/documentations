# Plugin-Skript

Plugin zum Ausführen von Skripten (Shell, PHP, Ruby …), HTTP-Anfragen und zum Abrufen von Informationen aus XML- oder JSON-Dateien.

# Einrichtung des Plugins

Die Einrichtung ist ganz einfach: Nachdem Sie das Plugin heruntergeladen haben, müssen Sie es nur noch aktivieren – das war’s schon.

![Konfiguration](../images/configuration.png)

Die einzige Option ist der Ort, an dem Jeedom die Skripte standardmäßig ablegt; es wird empfohlen, diesen nicht zu verändern.

# Konfiguration der Geräte

Die Konfiguration der Script-Geräte ist über das Menü „Plugin/Programmierung“ zugänglich.

So sieht die Seite des Script-Plugins aus (hier bereits mit einem Gerät):

![Ausstattungsliste](../images/liste_equipement.png)

Hier finden Sie die Liste Ihrer Skripte. Sobald Sie auf ein Gerät klicken, erhalten Sie:

![Ausstattung](../images/equipement.png)

Hier finden Sie alle Einstellungen für Ihre Geräte:

- **Name des Skript-Geräts**: Name Ihres Skript-Geräts
- **Kategorie**: Die Kategorien des Geräts (es kann mehreren Kategorien angehören)
- **Aktivieren**: Damit können Sie Ihre Geräte aktivieren
- **Sichtbar**: Macht es auf dem Dashboard sichtbar
- **Übergeordnetes Objekt**: Gibt das übergeordnete Objekt an, zu dem das Gerät gehört
- **Automatische Aktualisierung**: Ermöglicht die Festlegung eines Cron-Jobs zur automatischen Aktualisierung für alle Bestellungen vom Typ „Info“.
- **Verzögerung vor der Aktualisierung der Informationen nach einer Aktion**: Geben Sie eine Anzahl von Sekunden ein

![Steuerungen](../images/commandes.png)
Hier finden Sie die Liste der Befehle:

- **Name**: In diesem Feld geben Sie den Namen ein, den Sie Ihrer Bestellung/Information zuweisen möchten.
- **Symbol**: In diesem Feld können Sie Ihrem Namen ein Symbol zuweisen (in diesem Fall ersetzt Jeedom den Namen im Dashboard durch das Symbol).
- **Skripttyp**:
  - Der Typ **Skript**: dient hauptsächlich dazu, interne Jeedom-Skripte zu starten. Als Beispiel für den Skript-Typ dient die Konfiguration des Skripts zur Temperaturüberwachung des Raspberry Pi.
  - Der Typ **http**: Ermöglicht das Senden einer Anfrage an ein externes Gerät, ohne unbedingt auf eine Rückmeldung dieses Befehls warten zu müssen. Als Beispiel für den Typ http dient die Konfiguration einer Anfrage an ein Vera-Gerät, um ein Licht einzuschalten.
  - Der Typ **XML**: Ermöglicht das Abrufen von in XML kodierten Informationen von einem entfernten Gerät. Als Beispiel für den XML-Typ dient die Konfiguration des Skripts zur Abfrage eines Eco-Devices.
  - Der Typ **JSON**: Ermöglicht das Abrufen von in JSON kodierten Informationen von einem entfernten Gerät. Als Beispiel für den JSON-Typ dient die Konfiguration des Skripts zur Abfrage von Sickbeard (oder XBMC).
- **Typ** und **Untertyp**
- Das Feld **Anfrage**
  - Dieses Feld muss die Anfrage selbst enthalten oder den Pfad zum Skript, wenn im Feld „Skripttyp“ der Wert „Skript“ ausgewählt ist. Über die Schaltfläche „Durchsuchen“ können Sie die Datei auswählen, die sich im internen Ordner von Jeedom befindet.

        > Auf diesen Ordner kann per SSH zugegriffen werden unter ``/var/www/html/plugins/script/data/``. Zur Information: Der SSH-Befehl, damit ``www-data`` Der Eigentümer einer Datei ist entweder: ``sudo chown www-data:www-data NOMDUSCRIPT.EXTENSION``. Beachten Sie, dass ein Skript, um ausgeführt zu werden, zu ``www-data``.

  - Die Schaltfläche **Bearbeiten**: Ermöglicht es, eine der im Verzeichnis enthaltenen Dateien mithilfe eines internen Code-Editors zu bearbeiten, wodurch Zugriff auf den Code der Datei gewährt wird.
  - Die Schaltfläche **Neu**: Ermöglicht das Erstellen einer Befehlsdatei.

        > Vergessen Sie nicht, den Dateinamen sowie die vollständige Dateiendung anzugeben, da Ihr großartiges Skript sonst möglicherweise nicht funktioniert. Ohne Dateiendung kann Jeedom die mit Ihrer Datei verbundene Sprache nicht erkennen. Es ist möglich, diese Funktionsweise zu umgehen, indem Sie den Interpreter in der Shebang-Zeile angeben oder den Interpreter an die erste Position der Befehlszeile setzen; dieser Punkt wird weiter unten näher erläutert.

  - Die Schaltfläche **Löschen**: Ermöglicht das Löschen einer Befehlsdatei.

- Das Feld **Optionen**: Feld mit variablen Optionen, die von der gewählten Skripttyp-Auswahl abhängen.
- **Einheit**: Einheit der Daten (kann leer sein).
- **min/max**: Datengrenzen (können leer sein).
- **Protokollieren**: Ermöglicht die Protokollierung der Daten.
- **Anzeigen**: Ermöglicht die Anzeige der Daten auf dem Dashboard.

> **Wichtig**
>
> Sonderzeichen sollten im Pfad des Skripts oder in dessen Parametern so weit wie möglich vermieden werden. Zulässige Zeichen sind: Ziffern, Buchstaben (Groß- oder Kleinbuchstaben)

> **Wichtig**
>
> Im Abfragefeld (für HTTP, JSON, XML) können Sie JSON eingeben; Sie müssen ihm lediglich Folgendes voranstellen: `json::`, Beispiel `json::{"clef":"valeur"}`

# Die HTTP-Auswahl

![Beispiel](../images/exemple.png)

Ermöglicht es, eine URL aufzurufen oder die Antwort einer URL abzurufen.

- Ein Kontrollkästchen „SSL nicht überprüfen“: Wenn dieses Kontrollkästchen aktiviert ist, sendet Jeedom die Felder „Benutzername“ und „Passwort“ nicht mit der Anfrage. Jeedom versucht dann nicht, sich bei der Remote-Website bzw. dem Remote-Rechner anzumelden.
- Ein Kontrollkästchen „Leere Antwort zulassen“: Wenn dieses Kontrollkästchen aktiviert ist, wartet Jeedom nicht auf eine Antwort oder ignoriert jegliche Antwort auf den gesendeten Frame. In der Regel wird dieses Kontrollkästchen aktiviert, wenn Jeedom die Meldung „Curl-Fehler: Leere Antwort vom Server“ zurückgibt.
- Ein Kontrollkästchen „Fehler niemals melden“: Damit wird verhindert, dass bei einem Fehler eine Warnmeldung ausgegeben wird.
- Ein Feld „timeout“: Wird kein Wert angegeben, beträgt das Timeout der Anfrage standardmäßig 2 Sekunden; andernfalls gilt der angegebene Wert.
- ein Feld „Maximale Anzahl von Versuchen“: Standardmäßig maximal 4 Versuche.
- ein Feld „Benutzer“: zur Eingabe eines Benutzernamens.
- ein Feld „Passwort“: zur Eingabe eines Passworts.

# Die HTML-Auswahl

![HTML-Skript](../images/script_html.png)

Ermöglicht das Durchlaufen einer Webseite (HTML-Datei), um einen Wert daraus abzurufen. Die Syntax entspricht der von jQuery.

Das Optionsfeld verfügt über ein Feld „URL der HTML-Datei“: Dieses Feld enthält also den Link zu dem Server, auf dem die betreffende HTML-Datei gehostet wird.

# Die XML-Auswahl

![XML-Skript](../images/script_xml.png)

Ermöglicht das Abrufen von XML-Daten und das gezielte Suchen eines bestimmten Werts darin.

Das Optionsfeld verfügt über ein Feld „URL der XML-Datei“: Dieses Feld enthält somit den Link zu dem Server, auf dem die betreffende XML-Datei gehostet wird.

> **Wichtig**
>
> Es können nur Werte abgerufen werden, Attribute können nicht abgerufen werden.

# Die Wahl von JSON

![JSON-Skript](../images/script_json.png)

Ermöglicht das Abrufen von JSON und das gezielte Suchen eines bestimmten Werts darin.

Das Optionsfeld verfügt über ein Feld „URL der JSON-Datei“: Dieses Feld enthält somit den Link zu dem Server, auf dem die betreffende JSON-Datei gehostet wird.

# Beispiele

## HTTP: Steuerung einer Vera

Das Beispiel basiert auf einem Vera-Gerät und dient der Steuerung einer dimmbaren Glühbirne. Ich werde nicht näher darauf eingehen, wie man ein Vera-Gerät per HTTP-Anfrage steuert, da es im TLD-Forum bereits zahlreiche Antworten dazu gibt. Außerdem entspricht das Beispiel meiner Hardware und muss an Ihre angepasst werden.

> **Tipp**
>
> Ein Tipp für alle, die sich mit dem Schreiben von HTTP-Anfragen schwer tun: Überprüfen Sie zunächst die Syntax in Ihrem Browser und fahren Sie erst danach mit der Konfiguration in Jeedom fort. Wenn ein Aktionsskript nicht funktioniert, können Sie durch den Wechsel zu einem Info-/Sonstiges-Skript den zurückgegebenen Fehler einsehen.

Los geht’s:

- Wir legen ein Gerät an: zum Beispiel „KÜCHENBELEUCHTUNG“ (ich denke, wir haben alle eine Küche zur Hand)
- Man ordnet es einem übergeordneten Objekt zu: zum Beispiel VERA. So kann ich alle Befehle, die mit VERA zusammenhängen, unter einem einzigen übergeordneten Objekt bündeln.
- Wählen Sie Ihre Kategorie aus.
- Schalten Sie Ihr Gerät ein, aktivieren Sie nicht die Option „Sichtbar“ – wir werden später sehen, wie man es mit einem virtuellen Gerät verknüpft (das sieht schicker aus und ist WAF-freundlicher).
- Für die automatische Aktualisierung nichts eingeben – es handelt sich um einen Impulsbefehl, der durch das Drücken einer Taste oder eines Szenarios ausgelöst wird!
- Skriptbefehl hinzufügen
- Denken Sie daran, ein Backup zu erstellen

Erläuterungen:

- Name: 100 %, da wir eine Lampe mit voller Leistung einschalten werden
- Skripttyp: http
- Typ: Aktion (es handelt sich um einen Befehl)
- Untertyp: Standard
- Anfrage:

```url
http://<IP_VERA>:3480/data_request?id=lu_action&output_format=json&DeviceNum=12&serviceId=urn:upnp-org:serviceId:Dimming1&action=SetLoadLevelTarget&newLoadlevelTarget=100
```

> **Tipp**
>
> Die „100“ am Ende der Anfrage entspricht dem Prozentsatz der zuzuweisenden Leistung; wenn man also „0“ am Ende der Anfrage angibt, wird die Glühbirne ausgeschaltet.

Mit der Schaltfläche „Test“ können Sie Ihre Bestellung testen!

Sie können also mehrere Befehle für dasselbe Gerät festlegen, indem Sie beispielsweise einen Befehl mit 60 % für gedämpftes Licht einstellen, einen dritten mit 30 % für nächtliche Wege erstellen, um diese in einem Szenario zu kombinieren, …

Es ist auch möglich, ein Schieberegler-Steuerelement zu erstellen, indem man das Tag `#slider#` in der Abfrage:

```url
http://<IP_VERA>:3480/data_request?id=lu_action&output_format=json&DeviceNum=12&serviceId=urn:upnp-org:serviceId:Dimming1&action=SetLoadLevelTarget&newLoadlevelTarget=#slider#
```

> **Tipp**
>
> Wenn es sich bei Ihrem Befehl um eine Nachricht handelt, können Sie die Tags verwenden `#message#` und `#title#`, dasselbe gilt für eine Farbsteuerung mit dem Tag `#color#`oder als Schieberegler mit `#slider#` oder Liste mit `#select#`

## HTTP: Eine Benachrichtigung an XBMC senden

Ziel: Beim Öffnen einer Eingangstür eine Benachrichtigung an XBMC senden.

- Name: PUSH XBMC
- Skripttyp: http
- Typ: Aktion (es handelt sich um einen Befehl)
- Untertyp: Fehler
- Anfrage:

```url
http://IP_DE_XBMC:8080/jsonrpc?request={ %22jsonrpc%22:%222.0%22,%22method%22:%22GUI.ShowNotification%22,%22params%22:{ %22title%22:%22Mouvement%20Détecté%22,%22message%22:%22Porte%20Entrée%22},%22id%22:1}
```

Probieren Sie das doch einmal in einem Szenario aus!

XBMC-API [hier](http://wiki.xbmc.org/index.php?title=JSON-RPC_API/v6) (Nur die mit „required“ gekennzeichneten Felder sind Pflichtfelder)

Ziel: Eine Benachrichtigung an XBMC senden, wenn die Temperatur unter einen bestimmten Schwellenwert fällt

Nehmen Sie das obige Beispiel:

- ersetzen `Mouvement%20Détecté` von `Risque%20de%20gel`
- ersetzen `Porte%20Entrée` von `Température%20extérieur%20:%20#[EXTERIEUR][EXTERIEUR][TEMPERATURE]#`

Testen Sie anhand eines Szenarios `#[EXTERIEUR][EXTERIEUR][TEMPERATURE]# < 5` zum Beispiel

Aktion: Starten Sie das Skript über ein virtuelles Gerät, das mit Ihrem Skript verknüpft ist!

## SKRIPT

Das ist das Coolste, aber nicht am einfachsten zu erklären.

**Voraussetzung: Kenntnisse in der Skriptentwicklung**

>**WICHTIG**
>
> - Wenn das Skript an erster Stelle der Befehlszeile eine Shebang-Zeile enthält, startet das Skript-Plugin eine Shell, die das Skript gemäß der Anweisung in der ersten Zeile (Shebang) ausführt.
> - Wenn das erste Element der Befehlszeile eine vom System erkannte ausführbare Datei ist, zum Beispiel `/usr/bin/python3`: Das Skript-Plugin startet eine Shell, die diesen Befehl ausführt.
> - Wenn das Skript an erster Stelle der Befehlszeile keine Shebang-Zeile enthält UND das erste Element der Befehlszeile keine vom System erkannte ausführbare Datei ist, muss die Dateiendung Ihres Skripts unbedingt seinem Typ entsprechen. Das Skript-Plugin stützt sich in diesem Fall nämlich auf die Dateiendung des Skripts, um die auszuführende Datei zu ermitteln.

Im letzteren Fall startet das Skript-Plugin eine Shell, die die Datei wie in der Befehlszeile ausführt, sofern der Dateiname nicht auf .php, .py, .pl oder .rb endet.

Beispiele für Shebang-Zeilen:

```
#!/bin/csh -f
#!/bin/ksh
#!/usr/bin/env python3
#!/usr/bin/env php
#!/usr/bin/env node
```

Das Skript zur Temperaturüberwachung des Raspberry dient als Beispiel für die Verwendung des Skripttyps: Skript

Nachdem Sie das Skript heruntergeladen haben, können Sie über die Schaltfläche „Durchsuchen“ die Datei temp\_rasp.php auswählen.

Wenn Sie neugierig sind, können Sie den Inhalt der Datei einsehen, indem Sie auf die Schaltfläche „Bearbeiten“ klicken. Sie sollten dann den folgenden Code erhalten:

Dies ist ein PHP-Skript, das auch außerhalb von Jeedom problemlos wiederverwendet werden kann!

```php
<?php
$temp = shell_exec("cat /sys/class/thermal/thermal_zone0/temp");
$temp = $temp / 1000;
$temp = round($temp,1);
echo $temp;
?>
 ```

Hinweis: Konkret ist es die PHP-Funktion „echo“, die den Wert an Jeedom übergibt.

### Die Einstellungen

Daten aus Jeedom abrufen, um sie in einem Skript zu verarbeiten. Die Art des Abrufs hängt vom verwendeten Skripttyp ab:

- In der Zeile: `/var/www/html/plugins/script/data/my_script.php my_value`, das Argument `my_value` ist eine (feste) Zeichenfolge, die im PHP-Skript aus dem Argument-Array abgerufen wird `$argv` siehe <https://www.php.net/manual/fr/reserved.variables.argv.php> Weitere Informationen finden Sie hier.
- Wir haben zuvor gesehen, dass es möglich ist, dynamische Werte aus Jeedom abzurufen.
- In der Zeile: `/var/www/html/plugins/script/data/radio.py VOL #slider#`, das Argument `#slider#` wird auf diese Weise abgerufen `$argv[2]`. Wenn das Skript von Jeedom ausgeführt wird, ersetzt es automatisch `#slider#` durch den (numerischen) Wert des Schiebereglers. Siehe Google für weitere Details zum Abrufen von Parametern in Python.

- Ein weiterer Vorteil: Grundsätzlich können alle Variablen, auf die Jeedom zugreifen kann, vom Skript-Plugin genutzt werden:
  - Möchten Sie den Temperaturwert der Küche abrufen, um ihn außerhalb von Jeedom zu protokollieren?
  - Weiter `#[MAISON][CUISINE][Température]#` als Parameter an das Skript übergeben, und Jeedom ersetzt diesen durch den beim Senden ausgelesenen Wert.

Empfehlung zum Testen der Parameter im PHP-Skript:

```php
if (isset($argv)) {
    foreach ($argv as $arg) {
        $argList = explode('=', $arg);
        if (isset($argList[0]) && isset($argList[1])) {
            $_GET[$argList[0]] = $argList[1];
        }
    }
}
```

## Einfaches XML

Hier ist das Format des typischen XML-Dokuments:

```xml
<root>
    <led0>1</led0>
    <leds>
        <led1>toto</led1>
    </leds>
</root>
```

Wenn Sie den Wert von led0 in der Abfrage abrufen möchten, geben Sie „led0“ ein. Wenn Sie den Wert von led1 abrufen möchten, das ein Kind von „leds“ ist, geben Sie „leds > led1“ ein.

Beachten Sie, dass das Stammelement &lt;root&gt; im Abfragefeld nicht angegeben werden muss.

## Komplexes XML

```xml
<root>
    <led0>1</led0>
    <leds>
        <led1>toto</led1>
    </leds>
    <leds>
        <led1>tata</led1>
    </leds>
</root>
 ```

Die Syntax lautet:

`leds > 1 > led1` die als Antwort „tata“ liefert, wobei 1 die Indexnummer im Array ist!

## Komplexeres XML

```xml
<AKT_Data ID="SMS-Liste" ZeitSt="01.05.2017 18:55">
    <MesPar DH="HBCHa" StrNr="2167" Typ="02" Var="02">
        <Name>Tresa - Ponte Tresa, Rocchetta</Name>
        <Datum>01.05.2017</Datum>
        <Zeit>18:50</Zeit>
        <Wert>268.56</Wert>
        <Wert dt="-24h">268.51</Wert>
        <Wert Typ="delta24">0.051</Wert>
        <Wert Typ="m24">268.52</Wert>
        <Wert Typ="max24">268.56</Wert>
        <Wert Typ="min24">268.50</Wert>
    </MesPar>
    <MesPar DH="HBCHa" StrNr="2265" Typ="03" Var="02">
        <Name>Inn - Tarasp</Name>
        <Datum>01.05.2017</Datum>
        <Zeit>18:50</Zeit>
        <Wert>4.85</Wert>
        <Wert dt="-24h">7.98</Wert>
        <Wert Typ="delta24">-3.130</Wert>
        <Wert Typ="m24">6.15</Wert>
        <Wert Typ="max24">7.98</Wert>
        <Wert Typ="min24">4.85</Wert>
    </MesPar>
    <MesPar DH="HBCHa" StrNr="2270" Typ="02" Var="32">
        <Name>Doubs - Combe des Sarrasins</Name>
        <Datum>01.05.2017</Datum>
        <Zeit>18:00</Zeit>
        <Wert>500.65</Wert>
        <Wert dt="-24h">500.65</Wert>
        <Wert Typ="delta24">0.000</Wert>
        <Wert Typ="m24">500.65</Wert>
        <Wert Typ="max24">500.65</Wert>
        <Wert Typ="min24">500.64</Wert>
    </MesPar>
</AKT_Data>
```

So rufen Sie die Informationen aus dem Feld „Wert“ des ersten Blocks ab:

`MesPar>0>Wert>0` das also „268,56“ zurückgibt

Um das nächste Element in der „Struktur“ Wert zurückzugeben, muss lediglich die Laufnummer in der Struktur angegeben werden. Das ergibt für das Element `<Wert Typ="delta24">0.051</Wert>` Der folgende Code:

`MesPar>1>Wert>2`

Um zum nächsten „MesPar“-Block zu gelangen, muss man also den Index entsprechend ändern: beispielsweise die 1 durch eine 2.

ACHTUNG: Wenn sich die Reihenfolge in der XML-Datei ändert, funktioniert die Abfrage nicht mehr. Die Abfrage muss entsprechend der zurückgegebenen Reihenfolge angepasst werden.

## JSON

Ähnlich wie beim XML-Typ ist es möglich, Informationen aus einer JSON-Antwort auszulesen.

Zur Erläuterung werde ich mich auf die JSON-Daten der Sickbeard-App stützen (buuh … nicht so toll), aber hier steht ausschließlich die Technik im Vordergrund, nicht das Tool!

Der Zugriff auf diese Datei ist über die folgende URL möglich:

`http://<IP_DELAMACHINEQUIEBERGESICKBEARD>:8083/api/XXXX/?cmd=history&limit=3`

HINWEIS: XXXX ist die für jeden SICKBEARD spezifische API-Schlüsselnummer.

Bevor Sie mit der Konfiguration des JSON-Skript-Plugins beginnen, müssen Sie zunächst genau festlegen, welche Informationen abgerufen werden sollen, da wir hier das Konzept von Arrays in die Rückgabewerte integrieren werden.

Überprüfen Sie die Anzeige der Informationen in Ihrem Browser (getestet mit Chrome).

Beispiel für eine Rückmeldung:

```json
{
    "data": [
        {
            "date": "2014-09-10 01:37",
            "episode": 4,
            "provider": "RNT",
            "quality": "SD TV",
            "resource": "XXX",
            "resource_path": "XXXX",
            "season": 2,
            "show_name": "Totovaalaplage S2E4",
            "status": "Downloaded",
            "tvdbid": XXXXX
        },
        {
            "date": "2014-09-10 01:36",
            "episode": 3,
            "provider": "RNT",
            "quality": "SD TV",
            "resource": "XXXX",
            "resource_path": "XXX",
            "season": 2,
            "show_name": "Totovaalaplage S2E3",
            "status": "Downloaded",
            "tvdbid": XXXXX
        },
        {
            "date": "2014-09-10 01:21",
            "episode": 1,
            "provider": "Cpasbien",
            "quality": "SD TV",
            "resource": "XXXX",
            "resource_path": "XXXX",
            "season": 1,
ICI -->     "show_name": "Totovaplusauski mais Totovaalaplage S1E1",
            "status": "Snatched",
            "tvdbid": XXXX
        }
    ],
    "message": "",
    "result": "success"
}
```

Wenn wir den `show\_name` des dritten Elements in PHP zurückgeben möchten (wie HIER beschrieben), müssten wir Folgendes tun: `data > 2 > show\_name`, da der Index des Rückgabearrays bei Null beginnt.

In diesem Beispiel gibt die Schaltfläche „Testen“ die Ausgabe „Totovaplusauski, aber Totovaalaplage S1E1“ zurück.

Erläuterungen:

Beachten Sie die Syntax des Befehls „Abfrage“: Sie lautet „Element0 > Array-Index > Element1“.

Nachteile:

- Mit dieser Methode kann jeweils nur ein Element abgerufen werden.
- Wenn man alle Werte von „show\_name“ zurückgeben möchte, ist dies leider nicht möglich; man muss das Skript so oft wie nötig duplizieren.

## HTML

Hier werden wir versuchen, die neueste VDM-Datei abzurufen.

Zunächst muss die URL konfiguriert werden:

``http://www.viedemerde.fr``

Anschließend muss man den „Pfad“ des letzten VDM ermitteln. Dazu muss man auf die Website gehen, mit der rechten Maustaste auf das gewünschte Element klicken und dann das Element untersuchen. Man erhält:

![HTML-Beispiel 1](../images/exemple_HTML_1.png)

Das ist der komplexeste Teil, der ein wenig Analyse erfordert. Hier befindet sich mein Text in einem „a“-Tag, der wiederum in einem p-Element enthalten ist, welches wiederum ein div-Element der Klasse „post article“ ist. Ich muss also das erste `div`-Element mit den Klassen „post“ und „article“ sowie das erste `p`-Element auswählen und alles abrufen, was sich in den darin enthaltenen „a“-Tags befindet. Ich habe also: „div.post.article:first p:first a“.

Daraus ergibt sich also:

![HTML-Beispiel VDM](../images/exemple_HTML_VDM.png)

Für eine Aktualisierung in Echtzeit kann ein Cron-Job für die Aktualisierung eingerichtet werden.

> **Tipp**
>
> Bei der Einrichtung eines Cron-Jobs für ein Update setzt Jeedom automatisch das Kontrollkästchen „Ereignis“ – das ist völlig normal.

Nun können Sie sich ein Szenario vorstellen, bei dem Ihnen die letzte VDM per SMS zugeschickt wird.
