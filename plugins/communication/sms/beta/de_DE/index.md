# SMS-Plugin

Das SMS-Plugin ermöglicht die Kommunikation mit Jeedom über SMS. Außerdem kann Jeedom Ihnen im Falle eines Alarms (Alarm-Plugin, Szenario usw.) eine SMS senden.

> **WICHTIG**
>
> Um mit Jeedom zu kommunizieren, müssen Interaktionen konfiguriert worden sein.

# Einrichtung des Plugins

Nach dem Herunterladen des Plugins müssen Sie es lediglich aktivieren und den Port konfigurieren. Nach dem Speichern sollte der Daemon starten.
Das Plugin ist bereits standardmäßig konfiguriert, Sie müssen also nichts weiter tun. Sie können diese Konfiguration jedoch ändern. Hier finden Sie die Details:

- **SMS-Port**: Der USB-Port, an den Ihr GSM-Stick angeschlossen ist (dies kann beispielsweise /dev/ttyUSB0 sein; um ihn anzuzeigen, führen Sie einfach folgenden Befehl aus: `dmesg` und anschließend das Modem anzuschließen).

> **TIPP**
>
> Wenn Sie nicht wissen, welcher USB-Anschluss verwendet wird, können Sie einfach „Auto“ auswählen. Bitte beachten Sie, dass der Auto-Modus nur mit Huawei E220-Modems funktioniert.

> **WICHTIG**
>
> Achtung: Einige 3G-Sticks sind standardmäßig im Modem-Modus und nicht im GSM-Modus eingestellt. Sie müssen den Modus des Sticks mithilfe der Software Ihres Stick-Herstellers auf GSM (oder Text oder seriell) umstellen.

- **Übertragungsgeschwindigkeit**: Neuere Sticks arbeiten mit 115.200 Baud. Sie haben die Möglichkeit, auf 9.600 Baud umzuschalten, falls Ihre Hardware dies erfordert.
- **PIN-Code**: Hier können Sie den PIN-Code der SIM-Karte eingeben. Lassen Sie das Feld leer, wenn Sie keinen haben.
- **Textmodus**: Erweiterter Kompatibilitätsmodus, der nur verwendet werden sollte, wenn das Senden und/oder Empfangen von Nachrichten nicht funktioniert.
- **Nachrichten in Zeichenblöcke aufteilen**: Gibt die maximale Zeichenanzahl pro Textnachricht an.
- **SMS-Gateway (bei Fehler ändern: CMS 330 SMSC-Nummer nicht festgelegt)**: Nur ändern, wenn dieser Fehler auftritt `CMS 330 SMSC number not set`; in diesem Fall müssen Sie die SMS-Gateway-Nummer Ihres Mobilfunkanbieters angeben.
- **Signalstärke**: Empfangsstärke des Signals Ihres GSM-Sticks.
- **Netz**: Telefonnetz Ihres GSM-Sticks (kann auf „None“ stehen, wenn Jeedom es nicht abrufen kann).
- **Interner Socket-Port (gefährliche Änderung)**: Ermöglicht die Änderung des internen Kommunikationsports des Daemons.
- **Zyklus(e)**: Abfragezyklus des Daemons zum Senden und Empfangen von SMS. Ein zu niedriger Wert kann zu einer gewissen Instabilität führen.

# Konfiguration der Geräte

Die Konfiguration der SMS-Geräte ist über das Menü „Plugins → Kommunikation“ zugänglich.

Hier finden Sie alle Einstellungen für Ihre Geräte:

- **Gerätename**: Name Ihres SMS-Geräts.
- **Übergeordnetes Objekt**: Gibt das übergeordnete Objekt an, zu dem das Gerät gehört.
- **Aktivieren**: Damit können Sie Ihre Geräte aktivieren.
- **Sichtbar**: Macht Ihre Geräte auf dem Dashboard sichtbar.

Im Folgenden finden Sie einige spezifische Einstellungen:

- **Interaktionen deaktivieren**: Damit können Sie Interaktionen für alle Nummern dieses Geräts unterbinden (wenn Sie Interaktionen nur für bestimmte Nummern unterbinden möchten, können Sie mehrere Geräte anlegen)
- **Nachrichten von unbekannten Nummern zulassen**: Ermöglicht es, Nachrichten von unbekannten Nummern anzunehmen. Die empfangene Nachricht sowie die Nummer des Absenders sind wie bei jeder anderen Nachricht über die Befehle abrufbar. Interaktionen sind für diese Nummern weiterhin deaktiviert.
- **Unbekannte Nummern hinzufügen**: Ermöglicht es, die Nummer beim Empfang einer Nachricht von einer unbekannten Nummer automatisch zur Befehlsliste hinzuzufügen (und somit einen neuen Befehl zu erstellen).

> **ACHTUNG**
>
> Die Verwendung dieser Option kann gefährlich sein, da beim Empfang einer Nachricht von einer unbekannten Nummer automatisch ein entsprechender Befehl zur Nummer hinzugefügt wird.
> Wenn Sie auf demselben Gerät die Interaktionen aktivieren, bedeutet dies, dass jeder mit Ihrem Jeedom interagieren kann.
> Aktivieren Sie diese Option nur, wenn Sie sicher sind, dass Sie dieses Risiko in Kauf nehmen.

## Die Befehle

Jedes Gerät verfügt über folgende Bedienelemente:

- **Signal**: gibt die Signalstärke an;
- **Nachricht**: enthält die zuletzt empfangene SMS;
- **Absender**: Enthält den Namen des letzten Absenders, sofern dieser bekannt ist, andernfalls die Nummer;
- **Nachricht senden an**: Ein Aktionsbefehl, mit dem eine Nachricht oder eine SMS an eine benutzerdefinierte Nummer gesendet werden kann, ohne dass ein Kontakt angelegt werden muss. Auf diese Weise kann beispielsweise eine SMS an eine Nummer gesendet werden, die über einen Info-Befehl eines anderen Geräts unter Jeedom abgerufen wurde. Achtung: Die Nummer wird nicht überprüft; sie muss im internationalen Format angegeben werden.

Darüber hinaus können Sie beliebig viele weitere Aktionsbefehle für Ihre Kontakte erstellen. Für jeden davon müssen Sie folgende Angaben machen:

- **Name**: Der Name des Befehls;
- **Benutzer**: entsprechender Benutzer in Jeedom (ermöglicht es, bestimmte Interaktionen auf bestimmte Benutzer zu beschränken);
- **Nummer**: Telefonnummer, an die die Nachrichten gesendet werden sollen. Sie können mehrere Nummern angeben, indem Sie diese durch `;` (Beispiel: `+33612345678;+33698765432`). *WICHTIG*: Die Nummern müssen im internationalen Format angegeben werden (z. B. +33 für Frankreich). Die Nummer des Absenders muss genau mit einer der konfigurierten Nummern übereinstimmen (Leerzeichen, `00` anstelle von `+` und das nationale Format `06…` werden akzeptiert).

> **WICHTIG**
>
> Nur die in einem Gerät hinterlegten Telefonnummern können die Interaktionen nutzen, da nur diese autorisiert sind.

# Verwendung des Plugins

Die Funktionsweise ist recht standardmäßig, daher muss man ein neues Gerät hinzufügen und anschließend konfigurieren:

- Der Name davon lautet,
- Ob es aktiv ist oder nicht,

Anschließend müssen die Befehle hinzugefügt werden, die aus einem Namen und einer Nummer bestehen. Nur die in der Befehlsliste aufgeführten Nummern können eine Antwort von Jeedom erhalten (dies dient der Sicherheit und vermeidet es, bei jeder an Jeedom gesendeten SMS ein Passwort eingeben zu müssen). Sie können auch angeben, welcher Benutzer mit dieser Nummer verknüpft ist (zur Verwaltung der Berechtigungen bei Interaktionen).

Um mit Jeedom zu kommunizieren, reicht es anschließend aus, ihm eine Nachricht von einer autorisierten Nummer zu senden, wobei alle Interaktionen über das Interaktionssystem erfolgen.

>**BEISPIEL FÜR EINE INTERAKTION**:
>
> - Frage: *„Wie hoch ist die Temperatur im Zimmer?“*
> - Antwort: *„16,3 °C“*

# Liste der kompatiblen Schlüssel

- HUAWEI E220
- Alcatel One Touch X220L
- HSDPA 7,2 Mbit/s 3G-Mobilfunk
- HUAWEI E3372
- USB SIM800C (Baudrate 9600)

# Häufig gestellte Fragen

> **Mit einem Huawei E160-Stick erhalte ich keinen Empfang.**
>
>Man muss minicom installieren (`sudo apt-get install -y minicom`), dieses starten und eine Verbindung zum Modem herstellen, dann Folgendes ausführen:
>
>``` {.bash}
>AT^CURC=0
>AT^U2DIAG=0
>```
>
>Und im Plugin Folgendes tun:
>
>- Den ersten USB-Anschluss wählen, nicht den zweiten
>- Geschwindigkeit: 9600
>- Textmodus deaktiviert

> **Ich kann den USB-Anschluss meines USB-Sticks nicht finden**
>
>Stellen Sie sicher, dass Sie brltty nicht installiert haben (`sudo apt-get remove brltty` (um es zu löschen).

> **Nach einigen Stunden/Tagen erhalte ich keine SMS mehr und kann auch keine mehr versenden; ein Neustart des Daemons behebt das Problem**
>
>Überprüfen Sie Ihr USB-Kabel (ein defektes USB-Kabel führt oft zu solchen Problemen; es sollte auch nicht zu lang sein) und überprüfen Sie außerdem die Stromversorgung. Die Verwendung eines USB-Hubs wird dringend empfohlen.

> **Ich habe einen CME-Fehler XX**
>
>Hier finden Sie [hier](https://support.micromedia-int.com/hc/fr/articles/360010426299-Modem-GSM-CME-ERRORS-Erreurs-GSM-li%C3%A9es-%C3%A0-l-%C3%A9quipement-) Beschreibung der verschiedenen CME-Fehler.

> **Einrichtung des Alcatel One Touch X220L-Sticks**
>
>Wenn man den Schlüssel einsteckt, sieht man Folgendes:
>
>````
>root@jeedom:# lsusb
>Bus 002 Gerät 003: ID 1bbb:f000 T & A Mobile Phones
>````
>
>Achtung, falls Sie noch keine haben ``1bbb:f000`` Auf keinen Fall darf man die restliche Dokumentation befolgen; man muss die folgenden Zeilen am Ende der Datei hinzufügen ``/etc/usb\_modeswitch.conf`` :
>
>````
>########################################################
># Alcatel X220L
>DefaultVendor= 0x1bbb
>DefaultProduct= 0xf000
>MessageContent="55534243123456788000000080000606f50402527000000000000000000000"
>########################################################
>````
>
>Führen Sie anschließend den folgenden Befehl aus, um zu testen:
>
>````
>/usr/sbin/usb_modeswitch -c
>/etc/usb_modeswitch.conf
>````
>
>Das Ergebnis sieht folgendermaßen aus:
>
>````
>root@jeedom:~# lsusb
>Bus 002 Gerät 003: ID 1bbb:0017 T & A Mobile Phones
>````
>
>und die Symlinks unter /dev sind korrekt hinzugefügt:
>
>````
>root@jeedom:~# ls /dev/ttyUSB*
>/dev/ttyUSB0 /dev/ttyUSB1 /dev/ttyUSB2 /dev/ttyUSB3 /dev/ttyUSB4
>````
>
>Nun muss der Start des vorherigen Befehls über udev automatisiert werden:
>
>````
>root@jeedom:# vi /etc/udev/rules.d99-usb_modeswitch.rules
>SUBSYSTEM=="usb", ATTRS{idVendor}=="1bbb", ATTRS{idProduct}=="f000", RUN+="/usr/sbin/usb_modeswitch -c /etc/usb_modeswitch.conf"
>````
>
>Unter Jeedom muss man im SMS-Plugin (in meinem Fall) den folgenden „SMS-Port“ verwenden: ``/dev/ttyUSB3``. Im Grunde muss man jeden Anschluss ausprobieren, um den richtigen zu finden…

> **Der SMS-Daemon ist zwar gestartet, aber Sie erhalten keine SMS**
>
>Eine der möglichen Ursachen ist eine fehlerhafte Netzwerkkonfiguration. Überprüfen Sie unter „Einstellungen“ → „System“ → „Konfiguration“ → „Netzwerke“ den Inhalt des Feldes „URL oder IP-Adresse“. Dieser darf nicht „localhost“ oder „127.0.0.1“ lauten, sondern muss die IP-Adresse Ihres Jeedom oder dessen DNS-Namen enthalten.

> **Im Debug-Modus erscheint die Fehlermeldung „Timeout“**
>
>Dieser Fehler tritt auf, wenn der Schlüssel nicht innerhalb von 10 Sekunden nach einer Anfrage antwortet. Bekannte Ursachen können sein:
>
>- Inkompatibilität des GSM-Schlüssels,
>- Problem mit der Firmware-Version des Sticks.

> **Beim Start im Debug-Modus erhalte ich die Meldung: „Socket bereits in Gebrauch“**
>
>Das bedeutet, dass der Daemon gestartet ist, Jeedom ihn aber nicht beenden kann. Sie können entweder das gesamte System neu starten oder per SSH Folgendes ausführen: ``killall -9 refxcmd.py``.

> **Der Daemon lässt sich nicht starten**
>
>Versuchen Sie, es im Debug-Modus zu starten, um den Fehler zu sehen.

> **Ich habe mehrere USB-Anschlüsse für meinen GSM-Stick, obwohl ich nur einen habe**
>
>Das ist normal, aus einem unbekannten Grund erstellen GSM-Sticks 2 *(oder sogar mehr)* USB-Anschlüsse auf Systemebene. Man muss nur einen davon auswählen, egal welchen.

> **Jeedom sendet und empfängt keine SMS mehr**
>
>Dies tritt in der Regel auf, wenn der GSM-Stick keine Verbindung mehr zum Netzwerk herstellen kann. Versuchen Sie, ihn an einen anderen Ort zu stellen, um zu sehen, ob die Verbindung nach einigen Minuten wiederhergestellt wird.

>**Ich habe Empfangsprobleme: Es funktioniert ein paar Stunden lang, dann gar nichts mehr**
>
>Legen Sie die SIM-Karte in ein Handy ein und löschen Sie alle SMS auf der Karte (gesendete und empfangene).
