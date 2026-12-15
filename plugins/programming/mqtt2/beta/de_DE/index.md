# MQTT-Manager-Plugin

## Beschreibung

Mit dem Plugin **MQTT Manager** können Sie Jeedom mit einem bestehenden MQTT-Broker verbinden oder mithilfe des Plugins **Docker Management** einen lokalen Broker oder einen Broker unter Docker installieren.

Dieses Plugin vereint mehrere Funktionen:

- Als Grundlage für andere Plugins dienen, was alles rund um MQTT betrifft.

- Im „Standalone“-Modus durch die Erstellung von Aktions-/Info-Befehlen zum Senden und Empfangen von Nachrichten über MQTT.

- Steuerung von Jeedom über ein anderes MQTT-Gerät *(z. B. Nodered)*. Das Plugin kann sowohl Befehle ausführen als auch alle Jeedom-Ereignisse über MQTT weiterleiten.

# Konfiguration

Nach der Installation und Aktivierung des Plugins sollte die Installation der Abhängigkeiten beginnen, sofern die automatische Verwaltung nicht zuvor deaktiviert wurde. In diesem Fall müssen Sie auf die Schaltfläche **Neustart** klicken, um diese Installationsphase zu starten.

## Einrichtung des Plugins

Um mit der Konfiguration des Plugins zu beginnen, müssen Sie den Verbindungsmodus zum Broker aus den drei verfügbaren Optionen auswählen:

- **Lokaler Broker**: Der Mosquitto-Broker wird direkt auf dem Rechner installiert, auf dem Jeedom gehostet wird *(Standardmodus)*.

- **Lokaler Docker-Broker**: Der Mosquitto-Broker wird mithilfe des offiziellen **Docker Management**-Plugins automatisch in einem Docker-Container installiert und konfiguriert.

>**INFORMATION**
>
>In diesem Modus kann die Installation mehrere Minuten dauern.

- **Remote-Broker**: Wenn Sie einen bereits vorhandenen Broker verwenden, müssen Sie lediglich dessen Adresse angeben *(Beispiel: `mqtt://192.168.1.10:1883`)*.

Sobald der Mosquitto-Broker installiert ist *(falls erforderlich)*, können Sie mit der weiteren Konfiguration fortfahren:

- **Authentifizierung**: Sie können Benutzernamen und Passwörter für die Anmeldung festlegen:

  - Im lokalen Modus können Sie eine `nom d'utilisateur:mot de passe` Pro Zeile erhält jedes Identifikationspaar einen gültigen Zugriff auf den Broker. Falls noch keine Identifikation vorhanden ist, erstellt Jeedom automatisch eine.

  - Im Standalone-Modus reicht es aus, in der ersten Zeile das Paar anzugeben `identifiant:mot de passe` für Jeedom (Beispiel: Wenn der Benutzername `jeedom` und das Passwort `mqtt`, muss man folgende Angaben machen `jeedom:mqtt`).

>**WICHTIG**
>
  > Im lokalen Modus ist eine Authentifizierung erforderlich. Nach dem Hinzufügen muss Jeedom neu gestartet werden, damit die Änderung wirksam wird.

- **Jeedom-Stammthema**: Stammthema, um einen Befehl an Jeedom zu senden oder an das Jeedom Ereignisse weiterleitet. Achtung: Es sind maximal 1 oder 2 Ebenen zulässig.

- **Alle Ereignisse übertragen**: Aktivieren Sie das Kontrollkästchen, um alle Ereignisse der Jeedom-Befehle über MQTT zu senden.

- **Veröffentlichungsvorlage**: Formatierung der Veröffentlichung von Jeedom-Ereignissen *(mögliche Tags: `#value#`, `#humanName#`, `#unit#`, `#name#`, `#type#`, `#subtype#`)*.

- **Abonnierte Plugins**: Liste der Plugins, die das MQTT Manager-Plugin abonniert haben, in der Form `plugin(topic)`.

## Konfiguration der Geräte

Es ist möglich, MQTT-Geräte direkt im Plugin anzulegen.

Das Stamm-Topic des Geräts muss angegeben werden *(`test` (zum Beispiel)*, Achtung: Das Stammthema darf nicht mehr als zwei Ebenen haben (z. B. `niveau1/niveau2`) anschließend je nach Art der Steuerung:

- **Info-Befehle**: Geben Sie einfach das vollständige Thema an.
>Wenn Sie beispielsweise Folgendes eingeben: `toto/1`, alle Beiträge zu diesem Thema `test/toto/1` werden automatisch in den entsprechenden Befehl geschrieben. Das System kann Felder vom Typ JSON verarbeiten; in diesem Fall muss Folgendes eingegeben werden: `toto/1/key1` oder `toto/1/key1/key2` um eine Ebene tiefer zu gelangen.

- **Aktionsbefehle**: Geben Sie einfach das Thema und die Nachricht an.
>Wenn Sie beispielsweise Folgendes eingeben: `toto/2` mit folgender Botschaft `plop` Jeder Klick auf die Schaltfläche sendet die Nachricht `plop` zum Thema `test/toto/2`.

>**INFORMATION**
>
>In Befehlen vom Typ „Aktion“ können Sie die Tags verwenden `#slider#`, `#color#`, `#message#` oder `#select#` die bei der Ausführung des Befehls *(je nach Untertyp)* automatisch durch ihren Wert ersetzt werden. Ist die Nachricht hingegen vom Typ `json` Man muss das Präfix hinzufügen `json::`.

>**WICHTIG**
>
>Das Thema `jeedom` ist reserviert (dies kann in der Konfiguration geändert werden), daher darf nichts anderes darauf gesendet werden als Befehle zur Steuerung von Jeedom


# Jeedom über MQTT

Jeedom kann über MQTT gesteuert werden. Nachfolgend sind die verschiedenen möglichen Themen aufgeführt, wobei davon ausgegangen wird, dass das Stammthema lautet `jeedom` *(bitte anpassen, falls Sie die Standardkonfiguration geändert haben)*:

- `jeedom/cmd/set/#cmd_id#` : ermöglicht die Ausführung des Befehls mit der ID `#cmd_id#`. Sie können die Parameter in der Nachricht als Felder übergeben `json` je nach Untertyp des Befehls, zum Beispiel:
  - **Standard**: keine Parameter.
  - **Schieberegler**: `{slider : 50}`.
  - **Nachricht**: `{title : "coucou", message : "salut ca va ?"}`.
  - **Farbe**: `{color : "#96c927"}`.
  - **Liste**: `{select : 1}`.
  - **Info-Befehle**: Sie können direkt einen Wert senden oder auch ein Aktualisierungsdatum angeben *(optional)* `{value : "coucou", datetime : "2021-12-12 10:30:00" }`.

- `jeedom/cmd/get/#cmd_id#` : Abfrage des Wertes des Befehls mit der ID `#cmd_id#`. Jeedom sendet eine Antwort zurück `jeedom/cmd/value/#cmd_id#` mit dem Wert des Befehls als Nachricht.

- `jeedom/cmd/event/#cmd_id#` : Ereignis bezüglich der Bestellung mit der ID `#cmd_id#` mit der Botschaft `json` die verschiedene Informationen enthält, darunter den Wert der Bestellung.

# Den Mosquitto-Broker deinstallieren

Es gibt zwei Möglichkeiten, den lokal auf dem Rechner installierten Mosquitto-Broker zu deinstallieren:

- **Broker unter Docker**: Zunächst muss der Befehl **Löschen** für das Gerät verwendet werden `mqtt2_mosquitto` aus dem Plugin **Docker Management** *(Plugins > Programmierung > Docker Management)*. Anschließend können Sie dieses Gerät vollständig löschen.

- **Lokaler Broker**: In diesem Fall müssen Sie auf der Seite mit den allgemeinen Einstellungen des Plugins auf die rote Schaltfläche **„Mosquitto deinstallieren“** klicken.


# Auto-Discovery (Discovery)

Das Plugin kann verschiedene Modultypen automatisch erkennen. Dazu müssen Sie lediglich die automatische Erkennung auf der Hauptseite des Plugins aktivieren und den Daemon neu starten.

>**WICHTIG**
>
>Bei Modulen vom Typ Tasmota muss die Konfiguration des „Full Topic“ unbedingt wie folgt lauten: `%topic%/%prefix%/`


# Übertragung von Informationen zwischen zwei Jeedom-Systemen über MQTT

## Mit Assistent

Auf dem Jeedom-Quellgerät (dem Gerät, das die Informationen sendet) müssen Sie in die Plugin-Konfiguration gehen und unter „MQTT-Übertragung lokal“ auf „MQTT-Informationen“ klicken. Kopieren Sie anschließend den Inhalt des daraufhin angezeigten Fensters.
Auf dem Ziel-Jeedom (dem Empfänger) müssen Sie unter „MQTT-Übertragung lokal“ auf „Empfangen“ klicken und die zuvor kopierten Informationen einfügen.


## Manuell

Dank des Plugins ist es möglich, Befehle zwischen zwei Jeedom-Systemen zu übertragen (dieses System soll Jeelink ersetzen). So richten Sie es ein:

- **Auf der Jeedom-Quelle muss man**:
  - Konfigurieren Sie in den Einstellungen des MQTT-Manager-Plugins das Feld „Jeedom-Stammthema“. Standardmäßig lautet der Wert „jeedom“. Es wird empfohlen, für jedes Jeedom einen eindeutigen Wert festzulegen (z. B. „jeedom_salon“).
  - Anschließend können Sie entweder das Kontrollkästchen „Alle Ereignisse übertragen“ aktivieren (ebenfalls in den Einstellungen des MQTT-Manager-Plugins). Dies ist jedoch nicht besonders empfehlenswert, da dadurch alle Geräte an das Ziel-Jeedom gesendet werden. Am besten gehen Sie zu den Geräten, deren Daten Sie übertragen möchten, öffnen die erweiterte Konfiguration des Geräts (Schaltfläche oben rechts auf der Konfigurationsseite des Geräts) und aktivieren unter „Zusätzliche Informationen“ die Option „Gerät über MQTT übertragen“.
- **Auf dem Ziel-Jeedom muss Folgendes erfolgen**:
  - Ohne die Konfiguration des MQTT-Manager-Plugins müssen Sie das Feld „Verknüpftes Jeedom-Topic“ so einrichten, dass Sie den Wert des „Jeedom-Stamm-Topics“ der Jeedom-Quelle eingeben. Sie können mehrere Jeedom-Quellen angeben, indem Sie diese durch Kommas trennen. Achtung: Hier ist besondere Vorsicht geboten – die „Jeedom-Stamm-Topic“ darf auf den verschiedenen Jeedom-Systemen keinesfalls identisch sein. Dieses Feld ist die eindeutige Kennung des Jeedom-Systems, daher müssen die Werte unbedingt unterschiedlich sein.
  - Aktivieren Sie unter „Plugin“ -> „Programmierung“ -> „MQTT-Manager“ unbedingt die automatische Erkennung (standardmäßig deaktiviert).

Anschließend müssen Sie lediglich wieder zu Jeedom zurückkehren, dort weiterhin die Plugin-Konfiguration aufrufen und auf „Entdeckung senden“ klicken.

>**WICHTIG**
>
>Diese Konfiguration geht davon aus, dass die Jeedom-Instanzen mit demselben Mosquitto-Broker verbunden sind. Ist dies nicht möglich, müssen Sie einen der beiden Mosquitto-Broker so konfigurieren, dass er die Werte der gewünschten Topics an einen anderen Mosquitto-Broker sendet (siehe nächstes Kapitel), oder den Assistent-Modus nutzen, der alles für Sie erledigt.

>**WICHTIG**
>
>Wenn Sie den Wert des Felds „Veröffentlichungsvorlage“ (standardmäßig leer) geändert haben, erstellt die automatische Erkennung nicht die richtigen Befehle. In diesem Fall müssen Sie die Konfiguration selbst anpassen.


# Zwei verschiedene Mosquitto-Geräte verbunden

>**WICHTIG**
>
> Wenn Sie den Assistenten für die lokale Übertragung verwendet haben, müssen Sie diesen Abschnitt nicht befolgen – Jeedom hat bereits alles für Sie erledigt.

Es ist möglich, Topics zwischen mehreren Mosquitto-Instanzen zu verknüpfen. Hier ist die Konfiguration, die in Mosquitto hinzugefügt werden muss. Die Konfiguration muss nur auf einem der Mosquitto-Broker vorgenommen werden:

````
connection #NOM_CONNEXION#
address #REMOTE_ADDRESS#:#REMOTE_PORT#
topic # both 0 #LOCAL_TOPIC#/ #REMOTE_TOPIC#/
cleansession true
notifications false
remote_clientid #REMOTE_CLIENT_ID#
remote_username #REMOTE_USERNAME#
remote_password #REMOTE_PASSWORD#
local_username #LOCAL_USERNAME#
local_password #LOCAL_PASSWORD#
start_type automatic
````

Beispiel: Sie möchten von jeedom_2 aus Geräte an jeedom_1 senden, wobei Folgendes gilt:
- jeedom_1:
  - IP: 192.168.1.45
  - Stammthema: jeedom_1
  - Verwandtes Thema: jeedom_2
  - Authentifizierung: jeedom:password_1
- jeedom_2
  - Stammthema: jeedom_1
  - Authentifizierung: jeedom:password_2

Hier ist die Konfiguration, die Sie in jeedom_2 (Parameter „mosquito“) hinzufügen müssen:

````
connection jeedom_1
address 192.168.1.45:1883
topic # both 0 jeedom_2/ jeedom_2/
cleansession true
notifications false
remote_clientid jeedom_2
remote_username jeedom
remote_password password_1
local_username jeedom
local_password password_2
start_type automatic
````

>**HINWEIS**
>
> - `#NOM_CONNEXION#` : Das kann alles Mögliche sein und spielt keine Rolle. Sie können zum Beispiel „Quell-Jeedom-Name-Ziel-Jeedom-Name“ verwenden.
> - `#REMOTE_CLIENT_ID#` : Das spielt ebenfalls keine Rolle, man muss nur eine einzige Kette angeben
> - `#LOCAL_TOPIC#` : Name des lokalen Themas; häufig lautet dieser „Jeedom-Stammthema“ des lokalen Jeedom-Systems
> - `#REMOTE_TOPIC#` : Name des lokalen Themas; häufig lautet dieser „Jeedom-Stammthema“ des entfernten Jeedom-Geräts

>**WICHTIG**
>
> In Jeedom lauten die Anmeldedaten (`username` und `password`) sind auf der Konfigurationsseite des Plugins unter „Authentifizierung“ in folgender Form verfügbar: `username`:`password`

# Verbindung mit Jeedom über das Internet

>**WICHTIG**
>
> Dies sollten Sie nur tun, wenn sich Ihre Jeedom-Geräte nicht im selben lokalen Netzwerk befinden. Wenn Sie dies mit zwei Jeedom-Geräten im selben lokalen Netzwerk tun, kommt es zu Problemen hinsichtlich Leistung und Zuverlässigkeit sowie zu Datenverlusten im Falle eines Internetausfalls (oder bei Wartungsarbeiten an der Jeedom-Cloud). Zusammenfassend lässt sich sagen, dass diese Konfiguration nur als letzter Ausweg verwendet werden sollte.

Um Jeedom über das Internet zu verbinden, gibt es mehrere Möglichkeiten: Sie können einen Mosquitto-Server bei einem Cloud-Anbieter einrichten oder einen Ihrer Mosquitto-Server im Internet veröffentlichen (achten Sie dabei auf die Sicherheit; im Falle von Problemen kann Jeedom keine Haftung übernehmen). Oder Sie nutzen den Jeedom-Cloud-Dienst (der einzige in dieser Dokumentation behandelte Fall).

>**WICHTIG**
>
> Der Jeedom-Cloud-Dienst ist noch nicht für Nutzer verfügbar – wir müssen zunächst sicherstellen, dass alle Belastungs- und Zuverlässigkeitstests erfolgreich verlaufen sind.

Die Nutzung des Jeedom-Cloud-Dienstes ist ganz einfach: Auf dem Jeedom-Quellgerät (dem Gerät, das die Informationen sendet) müssen Sie lediglich die Plugin-Einstellungen aufrufen und unter „Jeedom Cloud“ auf „Senden“ klicken. Anschließend müssen Sie sich die „Jeedom-Cloud-ID“ notieren. Wechseln Sie anschließend zum Ziel-Jeedom (das die Informationen empfängt) und klicken Sie in der Plugin-Konfiguration auf „Empfangen“. Geben Sie dort die „Cloud-ID“ der Quelle ein (die Sie im vorherigen Schritt notiert haben).

Das war’s schon – jetzt müssen Sie nur noch in der Jeedom-Quelle die Geräte markieren, die übertragen werden sollen, und dann in der Konfiguration des Jeedom-Quell-Plugins auf „Erkennung senden“ klicken.

>**WICHTIG**
>
> Der Jeedom-Cloud-Dienst funktioniert nur mit Jeedom-Geräten, die mit demselben Market-Konto verknüpft sind. Es ist nicht möglich, Informationen zwischen Jeedom-Geräten auf verschiedenen Market-Konten zu übertragen.

# Häufig gestellte Fragen

>**Nach einem Update der Systempakete (apt) oder einem unbeaufsichtigten Upgrade funktioniert nichts mehr**
>
>Durch das Update des Mosquitto-Pakets wird die Dienstdatei auf die Standardwerte zurückgesetzt, sodass Mosquitto nicht mehr auf die richtige Konfigurationsdatei verweist. Um dies zu beheben, müssen Sie lediglich die Installation von Mosquitto über die Konfigurationsseite des Plugins erneut starten.
