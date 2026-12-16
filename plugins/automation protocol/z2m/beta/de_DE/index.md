# Jeezigbee-Plugin

>**WICHTIG**
>
>Die Dokumentation befindet sich derzeit in Arbeit. Schauen Sie gerne ab und zu wieder vorbei, um mehr über dieses Plugin zu erfahren.


**Das Jeezigbee-Plugin für Jeedom** baut auf der hervorragenden Arbeit rund um **die Open-Source-Bibliothek Zigbee2MQTT** auf und bietet **umfassende Kompatibilität mit verschiedenen Zigbee-Geräten**. Es ermöglicht die Kommunikation mit den folgenden Zigbee-Controllern:

-	**deCONZ (Conbee/Conbee 2/Raspbee/Raspbee 2-Stick)**: Vom Jeedom-Team getestet und für gut befunden. *(Die deCONZ-App muss nicht installiert werden)*
-	**EZSP (Silicon Labs)**: Getestet, validiert
-	**XBee**: Vom Jeedom-Team nicht getestet.
-	**Zigate**: Vom Team nicht getestet.
-	**ZNP (Texas Instruments)**: Getestet, für gut befunden

>**WICHTIG**
>
> Zunächst müssen Sie die Firmware Ihres Adapters aktualisieren (insbesondere bei EZSP, vor allem beim Popp-Adapter), da der Daemon sonst nicht funktioniert. Beziehen Sie sich dazu bitte auf die Dokumentation des Herstellers. Auf der offiziellen Zigbee2MQTT-Seite finden Sie die für Ihren Adapter verfügbaren Firmware-Versionen. [hier](https://www.zigbee2mqtt.io/guide/adapters/)

Darüber hinaus verfügt das Plugin über zahlreiche Tools, die Folgendes ermöglichen:

- die **Aktualisierung der Module** per OTA,
- die Visualisierung der Knoten und des **Netzwerkdiagramms**,
- die Verwaltung von **Gruppen**,
- die Unterstützung von **Binding**,
- Unterstützung für **Touchlink**

>**SEHR WICHTIG**
>
> Aufgrund der ständigen Änderungen bei Firmware und Hardware seitens der Hersteller sowie möglicher Fehler in deren Firmware (ohne dass man diese zwangsläufig über Jeedom aktualisieren kann, da die meisten Hersteller die entsprechenden Daten nicht bereitstellen), kann es vorkommen, dass ein als kompatibel gekennzeichnetes Modul nur teilweise kompatibel ist (eine Taste, die nicht funktioniert, oder kein Unterschied zwischen der Auf- und Ab-Taste, keine Übertragung der CO₂-Werte oder der Sensorwerte des Moduls…). Leider können wir Sie in der Liste nicht im Voraus darauf hinweisen, da:
>- Wir haben das betreffende Modul nicht unbedingt im Angebot; viele Module werden aufgrund von Nutzer-Feedback hinzugefügt
>- Von einer Woche zur nächsten kann sich das Modul geändert haben (neue Hardware, neue Firmware oder sogar ein neues Modul, dessen Name unverändert geblieben ist)
>Jeedom kann in keinem Fall für fehlende Funktionen (oder sogar für nicht funktionierende Module) haftbar gemacht werden, auch wenn diese als kompatibel angegeben sind. Wir sind ebenso wie Sie den vom Hersteller bzw. den Herstellern auferlegten Änderungen ausgesetzt.

# Konfiguration

## Einrichtung des Plugins

**Das Plugin „jeezigbee“** nutzt Abhängigkeiten, die zunächst installiert werden müssen (je nach System kann dies mehrere Stunden dauern).

Das Plugin nutzt das MQTT-Protokoll für die Kommunikation mit Jeedom; daher muss das MQTT-Manager-Plugin installiert und korrekt konfiguriert sein (in der Praxis sollte Jeedom alles selbst erledigen, falls dies nicht der Fall ist).

Sobald die Abhängigkeiten installiert sind, können Sie einen Zigbee-Controller konfigurieren, indem Sie **den Controllertyp und den Controller-Port** angeben und anschließend den Daemon (neu) starten.

In den Einstellungen des Plugins können Sie:

- Wählen Sie die Version von Zigbee2MQTT aus, indem Sie einfach die Versionsnummer in das dafür vorgesehene Feld eingeben (über die Schaltfläche neben diesem Feld können Sie die verfügbaren Versionen anzeigen). Speichern Sie anschließend die Änderungen und führen Sie die Abhängigkeiten erneut aus.
- Das Plugin zeigt Ihnen außerdem an, ob Sie (mindestens) die von Jeedom empfohlene Version haben. Es ist zwar nicht zwingend erforderlich, aber empfehlenswert, diese Version oder eine neuere zu verwenden.
- Sie können den Listening-Port der Zigbee2MQTT-Schnittstelle ändern (es wird jedoch nicht empfohlen, daran etwas zu ändern, es sei denn, Sie wissen genau, was Sie tun).
- Bei den EZSP-Steuerungen von Elelabs ist ein Firmware-Update möglich

### EZSP oder Ember (Controller von Silicon Labs)

Die Chip-Controller von Silicon Labs (darunter die der Atlas-, Luna- und Smart-Boxen) können mit zwei Arten von Controllern verwendet werden:

- **Ember**: der aktuelle Treiber für Zigbee2MQTT. Er erfordert die Firmware **EmberZNet 7.4 oder höher** auf dem Controller.
- **EZSP**: Der alte Treiber, der **von Zigbee2MQTT als veraltet eingestuft wurde** und für den keine Fehlerbehebungen mehr bereitgestellt werden. Er wird weiterhin für Controller benötigt, deren Firmware älter als Version 7.4 ist.

>**WICHTIG**
>
> Nicht alle Boxen und Schlüssel verfügen bereits über eine Ember-kompatible Firmware. Wechseln Sie nur dann zu Ember, wenn die Firmware Ihres Controllers die Version 7.4 oder höher hat: Bei einer älteren Firmware kann der Daemon nicht gestartet werden. Bleiben Sie in diesem Fall bei EZSP.

So wechseln Sie von EZSP zu Ember:

1. Aktualisieren Sie bei Bedarf die Firmware des Controllers (über die Schaltfläche **Firmware aktualisieren** in der Plugin-Konfiguration oder über das Tool des Herstellers) auf eine Version von EmberZNet 7.4 oder höher.
2. Wählen Sie in den Plugin-Einstellungen den Controller-Typ **Ember** aus und speichern Sie anschließend die Einstellungen.
3. Starten Sie den Daemon neu und überprüfen Sie in den Protokollen, ob Zigbee2MQTT ordnungsgemäß startet.

Sollten beim Start Probleme auftreten, wechseln Sie zurück zum Typ EZSP und starten Sie den Daemon neu.

>**WICHTIG**
>
> Das Plugin verfügt über zwei Modi: den lokalen Modus, bei dem sich alles auf Ihrem Jeedom befindet – dies ist der empfohlene Modus. Für fortgeschrittene Nutzer ist es möglich, den Remote-Modus zu verwenden; in diesem Fall verwaltet Jeedom Zigbee2MQTT nicht, sondern Sie müssen es selbst installieren (in der Regel auf einem Docker auf Jeedom oder auf einem anderen Rechner). Achtung: Im Remote-Modus müssen der MQTT-Manager und Zigbee2MQTT mit demselben MQTT-Broker (Mosquitto) verbunden sein.

>**WICHTIG**
>
> Wenn Sie das Programm zum ersten Mal verwenden und sich im lokalen Modus befinden, müssen Sie UNBEDINGT die Abhängigkeiten ausführen (auch wenn alles in Ordnung ist). Beachten Sie, dass Sie Zigbee2MQTT aktualisieren können, indem Sie einfach die Abhängigkeiten ausführen. Dort sehen Sie die neuen Versionen von Zigbee2MQTT. [hier](https://github.com/Koenkk/zigbee2mqtt/tags)

Um über das Jeezigbee-Plugin auf Zigbee2MQTT zuzugreifen (um beispielsweise das Entfernen eines Moduls zu erzwingen) müssen Sie in die Konfiguration des Jeezigbee-Plugins gehen, dann im Bereich „Konfiguration“ auf „z2m-Schnittstelle“ klicken. „Hier“ öffnen Sie die Weboberfläche von Zigbee2MQTT. Sobald Sie sich im Modul befinden, werden Sie nach der ID gefragt, die Sie auf der Konfigurationsseite von Jeezigbee finden.

Bitte beachten Sie, dass dies nur möglich ist, wenn Sie eine lokale Installation von Zigbee2MQTT nutzen.

## Kompatibilität

Hier finden Sie [hier](https://www.zigbee2mqtt.io/supported-devices/) Liste der mit dem Plugin kompatiblen Module

>**WICHTIG**
>
>Derzeit führt das Plugin eine automatische Konfiguration durch, d. h., es enthält keine spezifischen Einstellungen für ein bestimmtes Modul, sondern ruft die Informationen von Zigbee2MQTT ab, um die Befehle automatisch zu generieren. Das bedeutet, dass jedes mit Zigbee2MQTT kompatible Modul sofort mit dem Plugin funktionieren sollte. Allerdings führt dies dazu, dass eine enorme Anzahl von Befehlen generiert wird, die nicht immer alle nützlich sind. Wir sind gerade dabei, ein spezifisches Konfigurationssystem für bestimmte Module hinzuzufügen und so die Befehle sowie deren Darstellung zu verbessern.

## Konfiguration der Geräte

### Einbindung eines Zigbee-Moduls

Die Einbindung ist der komplexeste Teil bei Zigbee. Obwohl der Vorgang einfach ist, muss er oft mehrmals wiederholt werden, bis er erfolgreich ist. Über das Jeedom-Plugin ist es ganz einfach: Klicken Sie einfach auf die Schaltfläche **Einbindungsmodus**, woraufhin Sie 3 Minuten Zeit haben, um das Gerät einzubinden.

Das Einrichtungsverfahren ist für jedes Modul unterschiedlich. Bitte beachten Sie zur Durchführung die Dokumentation des Herstellers.

>**TIPP**
>
>Vergessen Sie auf keinen Fall, das Modul vor jeder Einbindung zurückzusetzen *(Reset)*. Achten Sie außerdem darauf, das Modul während der Einbindung im aktiven Zustand zu halten (achten Sie darauf, es nicht zu lange im aktiven Zustand zu lassen und nicht versehentlich einen Reset auszulösen).

Wie gewohnt können Sie Ihrem Gerät einen Namen geben, eine Kategorie oder ein übergeordnetes Objekt zuweisen und es aktivieren oder sichtbar machen.

Es stehen auch weitere, spezifischere Einstellungen zur Verfügung:

- **Identifikation**: Eindeutige Kennung des Geräts. Dies gilt auch bei einer erneuten Einbindung oder beim Wechsel des Zigbee-Controller-Typs.
- **Z2m-Controller**: Ermöglicht die Auswahl des Zigbee-Controllers, der mit dem Gerät kommuniziert (derzeit unterstützt das Plugin keine mehreren Controller)
- **Automatische Aktualisierung (Cron)**: Ermöglicht das Hinzufügen eines Cron-Jobs, der die Aktualisierung der Gerätewerte anfordert (Achtung: Es gibt keine Garantie dafür, dass das Modul diese Werte tatsächlich aktualisiert – es muss diese Funktion unterstützen).
- **Meldungen nicht zulassen, wenn das Gerät seit mehr als (s) nicht mehr gesehen wurde**: Jedes Zigbee-Gerät verfügt über ein Datum der „letzten Kommunikation“ (last seen). In seltenen Fällen kann es vorkommen, dass Zigbee2MQTT Meldungen des Geräts weiterleitet, obwohl dieses nicht mehr vorhanden ist (nicht mehr angeschlossen oder die Batterie leer). Um in diesem Fall „falsche“ Aktualisierungen der Befehle zu vermeiden, kann festgelegt werden: „Wenn die letzte Kommunikation des Geräts älter als X Sekunden ist, dann ignoriere die Aktualisierungen der Werte.“ Achtung: Diese Option ist erfahrenen Benutzern vorbehalten.

Im Bereich **Informationen** können Sie das Modell des Geräts einsehen. Dort finden Sie außerdem die grafische Darstellung des Geräts (die nicht bearbeitet werden kann, da sie von Zigbee2MQTT stammt) sowie den Zugriff auf die Konfiguration des Moduls

Auf der Registerkarte **Befehle** finden wir wie gewohnt die Befehle, mit denen wir mit dem Modul interagieren können.

### Konfiguration des Moduls

Hier finden Sie ein wichtiges Fenster:

- Informationen: Enthält alle nützlichen Informationen zu Ihrem Modul (Modell, Hersteller, Status, Stromversorgung, OTA, Beschreibung, Endpunkte ...)
- Konfiguration: Enthält die Konfigurationseinstellungen Ihres Moduls, sofern vorhanden (oftmals sind keine vorhanden, daher ist das Feld leer)
- Binding: Hier finden Sie das vorhandene Binding (Verbindung) (in der Regel steht Ihnen immer eine Leitung zur Verfügung, um Ihr Modul mit Ihrem Koordinator zu verbinden). Sie können auch eine Bindung zwischen zwei Modulen hinzufügen; achten Sie darauf, die Module mit Batterie beim Binden zu aktivieren. Wichtig: Die Bindung hängt vom Hersteller ab (und nicht vom Plugin); einige Hersteller unterstützen keine direkte Bindung, sodass unbedingt eine Gruppe erforderlich ist. Außerdem gibt es Inkompatibilitäten zwischen verschiedenen Herstellern (wir können leider keine Liste davon erstellen).
- Berichterstellung: Sofern das Modul dies unterstützt, können Sie hier festlegen, wie oft die Informationen des Moduls an den Koordinator (also Jeedom) gesendet werden sollen
- Rohdaten: Dienen ausschließlich dem Support; diese werden bei Problemen mit einem Modul von Ihnen angefordert.

### Modul nicht erkannt

Wenn das Modul vom Plugin nicht erkannt wird (keine Befehle), muss man nachsehen, [hier](https://www.zigbee2mqtt.io/supported-devices/): Wenn es unterstützt wird, sollten Sie sich an den Jeedom-Support wenden (oder in der Community posten), damit geprüft wird, woran es liegt. Wenn Ihr Modul nicht in der Liste der von Zigbee2MQTT unterstützten Module aufgeführt ist, müssen Sie warten, bis es hinzugefügt wird.

>**INFORMATION**
>
>Das Jeedom-Team behält sich das Recht vor, Integrationsanfragen abzulehnen. Es ist immer ratsam, sich für Geräte zu entscheiden, deren Kompatibilität bereits bestätigt ist.

## OTA-Modul-Updates

OTA-Updates *(Over-The-Air)* sind Firmware-Updates für die Module. Der Vorgang kann einige Zeit in Anspruch nehmen (je nach Anzahl der Module mehrere Stunden), sorgt jedoch insgesamt für eine höhere Zuverlässigkeit des Zigbee-Netzwerks. Um ein Modul aktualisieren zu können, muss der Hersteller die entsprechende Firmware bereitstellen:

- Was **Ikea** und **Ledavance** betrifft, werden die Firmware-Versionen direkt online zur Verfügung gestellt, wo das Plugin sie abruft.
- Für weitere Informationen (siehe [hier](https://github.com/Koenkk/zigbee-OTA/tree/master/images)) stellt der Hersteller in bestimmten Fällen inoffiziell ein Update zur Verfügung.
- Für alle anderen ist es nicht möglich, das Modul über das Plugin zu aktualisieren.

Über die Modulkonfiguration können Sie eine Überprüfung der Firmware anfordern sowie das OTA-Update starten.

# Greenpower

Die Greenpower-Technologie wird normalerweise vom Plugin unterstützt; sie wird derzeit von Jeedom SAS geprüft.

# Zigbee-Netzwerke

Der Aufbau eines hochwertigen Zigbee-Netzwerks wird durch die im Plugin bereitgestellten Tools erheblich erleichtert. Rufen Sie die Übersichtsseite des Plugins auf, auf der alle Geräte aufgelistet sind, und klicken Sie auf die Schaltfläche **Zigbee-Netzwerke**, um verschiedene Informationen und Aktionen rund um das Zigbee-Netzwerk sowie eine grafische Darstellung desselben aufzurufen.

## Konfiguration

Hier finden Sie alle erweiterten Einstellungen von Zigbee2MQTT. Bitte beachten Sie, dass es sich um eine von Zigbee2MQTT generierte Liste handelt (daher ist alles auf Englisch).

## Netzwerkdiagramm

Die Netzwerkgrafik bietet einen Überblick über das Zigbee-Netzwerk und die Kommunikationsqualität mit den verschiedenen Modulen. Denken Sie daran, diese von Zeit zu Zeit zu aktualisieren (dies dauert etwa zehn Minuten und kann Ihr Zigbee-Netzwerk verlangsamen). Nach Abschluss der Aktualisierung müssen Sie das Fenster **Zigbee-Netzwerke** schließen und erneut öffnen.

>**WICHTIG**
>
>Die Netzwerkgrafik dient nur zur Veranschaulichung und ist möglicherweise nicht ganz korrekt (insbesondere bei Modulen mit Batterie, die ihre Routing-Informationen oft nicht oder manchmal gar nicht übermitteln)

## Das Netzwerk optimieren

Um die Zuverlässigkeit Ihres Zigbee-Netzwerks zu optimieren, **wird dringend empfohlen, mindestens drei Router-Module dauerhaft mit Strom zu versorgen und diese nicht vom Stromnetz zu trennen**. Tatsächlich haben wir bei unseren Tests festgestellt, dass sich die Zuverlässigkeit und Ausfallsicherheit des Zigbee-Netzwerks deutlich verbessert, wenn Router-Module hinzugefügt werden. Es wird übrigens empfohlen, diese als Erstes einzubinden, da es andernfalls 24 bis 48 Stunden dauern kann, bis die „Endgeräte“ *(Nicht-Router-Module)* sie erkennen.

Ein weiterer wichtiger Punkt: Beim Entfernen eines Router-Moduls kann es vorkommen, dass ein Teil der „Endgeräte“ *(Nicht-Router-Module)* für eine mehr oder weniger lange Zeit *(mehrere Stunden oder sogar länger)* oder sogar dauerhaft verloren geht und Sie diese erneut hinzufügen müssen.
Leider liegt dies an der Art und Weise, wie der Hersteller die Integration seiner Hardware in ein Zigbee-Netzwerk vorgesehen hat, und kann daher nicht durch das Plugin behoben werden, da dieses den Routing-Teil nicht verwaltet.

Abschließend möchten wir noch einmal darauf hinweisen – auch wenn dies für manche selbstverständlich sein mag –, dass WLAN- oder Remote-Zigbee-Gateways per Definition weniger zuverlässig sind als USB-Gateways. Das Jeedom-Team empfiehlt daher die Verwendung eines USB-Zigbee-Gateways.

# Gruppe

In Jeedom ist es möglich, Zigbee-Gerätegruppen zu erstellen. Da diese Gruppen alles Mögliche enthalten können, ist es Jeedom nicht möglich, die Befehle darin zu verwalten – Sie müssen diese daher selbst hinzufügen. Das geht ganz einfach: Klicken Sie einfach auf die Schaltfläche zum Hinzufügen eines Befehls, geben Sie ihm einen Namen und übernehmen Sie die logische ID, den Typ und den Untertyp eines der Geräte aus der Gruppe, die den gewünschten Befehl enthält. Beachten Sie, dass Jeedom in den Gruppen sowohl Befehle vom Typ „Aktion“ als auch vom Typ „Info“ verwaltet.

# Externer Wandler

Mit Zigbee2MQTT können Sie externe Konverter hinzufügen (um Module zu unterstützen, die nicht offiziell unterstützt werden). Um einen externen Konverter hinzuzufügen, klicken Sie in der Plugin-Konfiguration (Plugin -> Plugin-Verwaltung -> Jeezigbee) in der Zeile „Konverter“ auf die Schaltfläche „Bearbeiten“ und legen Sie Ihren Konverter in dem von Jeedom angezeigten Ordner ab bzw. bearbeiten Sie ihn dort.

>**WICHTIG**
>
>Der Support umfasst nicht die Erstellung und Nutzung externer Konverter.

# Spezielle Steuerungen

## IR-Steuerung

Bei Modulen, die IR-Codes senden, ist die Situation etwas speziell, da es keine vordefinierte Liste von IR-Codes gibt. Sie müssen daher den IR-Befehl selbst herausfinden und anschließend in Jeedom einen Befehl mit der logischen ID hinzufügen: `ir_code_to_send::VOTRE CODE IR`

## Individuelle Steuerung

Dieser Abschnitt richtet sich eher an fortgeschrittene Benutzer, die spezifische Befehle hinzufügen möchten. Alles spielt sich in der logischen ID des Befehls ab:
- Aktion: `json::{"temperature":25}` zum Senden `{"température":25}` zum Thema `set` Um einen Befehl an ein Unterthema zu senden, reicht es beispielsweise aus, Folgendes einzugeben: `/arm_mode` im Unterthema und `json::{"mode":"arming_stay"}` in der logischen ID zum Senden `{"mode":"arming_stay"}` auf `set/arm_mode`
- Info: `temperature` um das Feld abzurufen `temperature` aus den JSON-Daten der Geräte oder `temperature::min` um die Unterfelder abzurufen `min` der Tabelle `temperature` der Geräte

>**HINWEIS**
>
> Für Befehle vom Typ „Aktion“ können Sie die folgenden Tags verwenden `#slider#`, `#message#`, `#title#` oder `#select#` je nach Untertyp des Befehls, um einen Parameter zu übergeben

# Sonoff E-USB-Stick

## Automatische Website

Auf dieser Website können Sie mit Chrome (Edge sollte ebenfalls funktionieren) Ihren USB-Stick an Ihren PC anschließen und ihn automatisch mit der neuesten Firmware flashen:

[Silabs Firmware-Flasher](https://darkxst.github.io/silabs-firmware-builder/)

## Befehlszeilenmodus mit Firmware-Auswahl

Mit dieser Methode können Sie den Schlüssel unter Linux mit der Firmware Ihrer Wahl flashen:



```
apt install -y python3-pip python3.11-venv
python3 -m venv flash
flash/bin/pip3 install universal-silabs-flasher
cd flash/
bin/universal-silabs-flasher --device /dev/ttyUSB0 --bootloader-reset sonoff probe
bin/universal-silabs-flasher --device /dev/ttyUSB0 --bootloader-reset sonoff flash --firmware ../ncp-uart-sw_EZNet7.4.3_V1.0.0.gbl
bin/universal-silabs-flasher --device /dev/ttyUSB0 --bootloader-reset sonoff probe
```

Liste der [Firmware](https://github.com/itead/Sonoff_Zigbee_Dongle_Firmware/tree/master/Dongle-E).

Achten Sie darauf, beim Flashen den richtigen GBL-Dateinamen anzugeben.

# Häufig gestellte Fragen

[Link](https://www.zigbee2mqtt.io/guide/installation/20_zigbee2mqtt-fails-to-start.html) Zu den FAQ von Zigbee2MQTT

>**Ich habe unten rechts jede Menge blaue Benachrichtigungen und verstehe nichts davon**
>
>Wir sind gerade dabei, die von Zigbee2MQTT gesendeten Nachrichten nach nützlichen und nicht nützlichen zu sortieren; standardmäßig zeigen wir jedoch lieber alle an.

>**Ich habe seltsame Fehler bei batteriebetriebenen Modulen oder Probleme beim Einbinden**
>
>Wir haben festgestellt, dass ein Großteil der Probleme bei batteriebetriebenen Modulen auf die Batterien zurückzuführen ist oder möglicherweise auf Probleme beim Zurücksetzen der Module vor der Einbindung. Auch wenn diese neu zu sein scheinen, empfiehlt es sich, sie mit neuen Batterien zu testen, um diese Möglichkeit auszuschließen.

>**Mein Modul entlädt seine Batterien sehr schnell**
>
>Stellen Sie sicher, dass auf Ihrem Zigbee-Stick die aktuelle Firmware installiert ist. In 90 % der Fälle ist ein übermäßiger Batterieverbrauch auf ein Problem mit der Firmware zurückzuführen.

>**Ich kann keine neuen Module hinzufügen**
>
>Dafür gibt es mehrere Möglichkeiten:
>- Sie verfügen bereits über viele Module und haben die Obergrenze für die Anzahl der direkt verbundenen Module (in der Regel 31) überschritten. Versuchen Sie es mit dem Hinzufügen von Router-Knoten (Achtung: Da es keinen einheitlichen Standard für Router-Knoten gibt, kann es zu Inkompatibilitäten zwischen verschiedenen Herstellern kommen...).
>- Sie nutzen Conbee: Versuchen Sie, den Stick für 2 Minuten auszustecken, ihn wieder einzustecken und den Daemon neu zu starten; dies ist ein bekanntes Problem bei Conbee-Sticks (auch unter Deconz), es ist ein „Cold Reboot“ erforderlich, damit die Einbindung wieder funktioniert
>- Sie haben eine SSD über USB 3 angeschlossen. Versuchen Sie, sie an einen USB-2-Anschluss anzuschließen.

>**Ich habe nicht so viele Befehle wie Tasten auf meiner Fernbedienung**
>
>Auf meiner Fernbedienung habe ich zum Beispiel zwei Tasten, aber in der Jeedom-Befehlsliste habe ich nur einen Befehl!!! Das ist normal; der Befehl in Jeedom nimmt je nach gedrückter Taste einen anderen Wert an. Am einfachsten lässt sich das überprüfen, indem man unter „Erweiterte Konfiguration“ (oben rechts) und dann unter „Protokolle“ (ebenfalls oben rechts) die Tasten der Fernbedienung drückt, um die unterschiedlichen Werte der Befehle zu sehen.

>**Ich habe kein Bild von meinem Modul**
>
>Das ist kein Problem, es bedeutet nicht, dass es nicht verwendet oder erkannt wird – das Bild dient lediglich zur Veranschaulichung. Wenn Sie es wirklich haben möchten, wenden Sie sich bitte an den Support, damit dieser überprüft, warum es bei Ihnen nicht vorhanden ist (in der Regel liegt es an einem nicht standardmäßigen Zeichen im Modellnamen des Moduls).

>**PAN_ID und Netzwerk-Schlüssel ändern**
>
>Sobald die Änderung in der Jeedom-Benutzeroberfläche oder in Zigbee2MQTT vorgenommen wurde, muss der Daemon beendet und die Datei „coordinator_backup.json“ gelöscht werden (sie befindet sich in `/var/www/html/plugins/z2m/data`), den Daemon neu starten.

>**Ich erhalte die Fehlermeldung `Error: Reset error: Error: {"sequence":-1} after 10000ms` sowie einen ELELABS-Schlüssel oder eine Atlas-Box**
>
>Sie müssen die Firmware Ihres Zigbee-Sticks aktualisieren. Klicken Sie dazu in den Einstellungen des Jeezigbee-Plugins auf „Firmware aktualisieren“, füllen Sie die verschiedenen Felder des Fensters aus und bestätigen Sie anschließend. Achten Sie darauf, dies auf keinen Fall auf einer Luna-Box durchzuführen, da dies den Zigbee-Stick beschädigt. Sollte die Aktualisierung nicht funktionieren, versuchen Sie es mit einer „Bootloader-Korrektur“.

>**Mein Gerät wird nicht erkannt**
>
>Wenn Ihr Gerät nicht erkannt wird, wird es von der Zigbee2MQTT-Bibliothek noch nicht unterstützt. Es ist möglich, einen Konverter für Ihr Gerät zu erstellen. Weitere Informationen finden Sie in der Dokumentation [Unterstützung neuer Geräte](https://www.zigbee2mqtt.io/advanced/support-new-devices/01_support_new_devices.html) sowie für Tuya-Geräte. [Unterstützt die neuen TuYa-Geräte](https://www.zigbee2mqtt.io/advanced/support-new-devices/02_support_new_tuya_devices.html).
>
>Wie dem auch sei, man muss einen Ausweg finden, indem man [GitHub hier](https://github.com/Koenkk/zigbee2mqtt/issues)
>
>Sobald der Konverter erstellt ist, muss er in das Plugin eingefügt werden, um ihn zu testen.
>1) Im Jeedom-Datei-Editor,
>- Erstellen Sie einen Ordner mit dem Namen der Marke Ihrer Geräte unter „plugin/z2m/core/converters“>
>- Zu diesem Ordner wechseln
>- Erstellen Sie eine Datei mit dem Namen „Marke_Referenznummer des Geräts.js“. In diesem Beispiel verwenden wir „Tuya_TZE204_81yrt3lo.js“.
>- Fügen Sie in diese Datei die Elemente des Konverters ein.
>- Datei speichern und schließen.
>
>2) Den Plugin-Daemon neu starten

>**SONOFF-Schlüssel, Modell P: Firmware-Update und Behebung des Problems „unknown record type 3“**
>
>Im Forum wurde eine Anleitung zum Flashen des Sticks veröffentlicht. Wenn Sie die Fehlermeldung „unknown record type3“ erhalten, müssen Sie Ihre .hex-Datei wie im Tutorial beschrieben in eine .bin-Datei konvertieren. Vielen Dank an JeedGeek für die Erklärung. [hier](https://community.jeedom.com/t/flasher-sa-cle-usb-zigbee-sonoff-p-avec-lutilitaire-ti-sous-windows/109453)

>**Ich erhalte eine Fehlermeldung beim Aktualisieren der Firmware auf Luna**
>
>Sie müssen den Daemon des Plugins deaktivieren (Plugin -> Plugin-Verwaltung -> Jeezigbee, dann Automatische Verwaltung -> Deaktivieren) und die Luna neu starten (Einstellungen -> System -> Neustart). Sobald die Box neu gestartet ist, müssen Sie das Firmware-Update erneut starten. Achtung: Dies kann bis zu 10 Minuten dauern. Vergessen Sie nicht, nach Abschluss des Updates die automatische Verwaltung des Daemons wieder zu aktivieren.

>**Ich erhalte die Fehlermeldung „Start wird verweigert, da die Konfiguration ungültig ist. Folgende Fehler wurden festgestellt: devices/0xXXXXXXXXXXXXXXXX/homeassistant muss ein Objekt sein, null“**
>
>Das ist ein Fehler in zigbee2mqtt. Gehen Sie in der Jeedom-Konfiguration auf den Reiter „OS/DB“ und dann auf „Datei-Editor“. Dort navigieren Sie zu „plugins/z2m/data“ und öffnen die Datei „configuration.yaml“. Suchen Sie in dieser Datei die Zeile „homeassistant“, löschen Sie sie und starten Sie den Daemon neu.

>**Ich erhalte die Fehlermeldung „Die Konfiguration stimmt nicht mit der Adapter-Sicherung überein“**
>
>Gehen Sie in die Jeedom-Konfiguration, dann zu „OS/DB“ und anschließend zum Dateieditor. Wechseln Sie dann in den Ordner „plugins/z2m/data“ und löschen Sie die Datei „coordinator_backup.json“.

>**Ich erhalte die Fehlermeldung „Start wird verweigert, da die Konfiguration ungültig ist. Folgende Fehler wurden festgestellt: 0850 device_options muss ein Objekt sein“**
>
> Gehen Sie in die Jeedom-Konfiguration, wählen Sie die Registerkarte „OS/DB“, klicken Sie auf den Dateieditor und navigieren Sie dort in den Ordner `plugins/z2m/data`, öffnen Sie die Datei „configuration.yml“ (oder „configuration.yaml“) und löschen Sie die Zeile, die „device_options“ enthält, und starten Sie anschließend den Daemon neu
