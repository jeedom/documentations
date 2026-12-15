# Google Smart Home-Plugin

Dieses Plugin ermöglicht Folgendes:

- die native Implementierung von Google für die Verwaltung vernetzter Objekte nutzen

Es gibt zwei Betriebsarten:

- Standalone: Sie erstellen die Anwendungen im Entwicklermodus auf der Google-Seite und verbinden anschließend Ihr Jeedom mit dem Google-Dienst
- Cloud: über einen von Jeedom bereitgestellten Cloud-Dienst

> **Wichtig**
>
> Für den Cloud-Modus ist ein Abonnement für Sprachdienste erforderlich (3 Monate gratis beim Kauf des Plugins). Sie können Ihr Abonnement verwalten [hier](https://market.jeedom.com/index.php?v=d&p=profils#services)

> **Wichtig**
>
> GOOGLE schreibt vor, dass Ihr Jeedom über HTTPS erreichbar sein muss (das Plugin funktioniert nicht über HTTP) und über ein gültiges Zertifikat verfügen muss (also kein selbstsigniertes Zertifikat).
>
> Dank der Service Packs „Power“ oder „Ultimate“ ist Ihr Jeedom über HTTPS erreichbar.
> Wenn Sie über ein Community Service Pack verfügen, müssen Sie selbst ein von einer Zertifizierungsstelle ausgestelltes SSL-Zertifikat installieren (z. B. Let's Encrypt).

> **Wichtig**
>
> Das Plugin unterstützt keine Geräte mit Doppelfunktionen (2 Ausgänge, wie bei einigen Fibaro-Z-Wave-Modulen). Man muss unbedingt zwei virtuelle Ausgänge verwenden, um die Funktion aufzuteilen.

# Cloud-Modus

> **WICHTIG**
>
> Es ist wichtig, die folgenden Schritte in der angegebenen Reihenfolge durchzuführen!!!

> **WICHTIG**
>
> Wenn Sie eine Fehlermeldung erhalten, die besagt, dass Ihr Passwort oder Ihr Benutzername falsch ist, müssen Sie Folgendes tun:
> - Überprüfen Sie, ob Google Home im Market aktiv ist
> - Falls dies der Fall ist, sind Sie sich sicher, dass Ihre Anmeldedaten korrekt sind (bitte beachten Sie die Groß- und Kleinschreibung)?
> - Falls dies der Fall ist, ändern Sie Ihr Passwort im Market und in den Einstellungen des Sprachassistenten-Dienstes (Market-Profilseite, Registerkarte „Meine Dienste“) und speichern Sie die Änderungen.

Nach der Installation des Plugins müssen Sie lediglich die Plugin-Einstellungen aufrufen, den Cloud-Modus auswählen und dann auf „Senden“ klicken (dadurch werden die Anmeldedaten an die API des Plugins im Market gesendet).

Anschließend müssen Sie in Jeedom unter „Kommunikation/Google Smart Home“ auf „Speichern“ klicken, um Ihre Erstkonfiguration zu übermitteln. Es muss mindestens ein Gerät den Status „OK“ aufweisen (andernfalls kommt es bei der Verbindung mit Google Home zu Problemen). <-> Jeedom (sonst kommt es zu einem Fehler)

Anschließend müssen Sie in der Google Home-App auf die erste Registerkarte gehen und auf „Hinzufügen“ (das „+“) klicken:

![gsh](../images/gsh29.png)

Anschließend ein Gerät konfigurieren:

![gsh](../images/gsh30.png)

Zu „Funktioniert mit Google“:

![gsh](../images/gsh31.png)

Suchen Sie anschließend in der Liste mit der Suchfunktion (Lupe oben rechts) nach „Jeedom Smarthome“ und klicken Sie darauf:

![gsh](../images/gsh32.png)

Geben Sie hier Ihre Market-Zugangsdaten ein (also die von Market, nicht die von Jeedom).

![gsh](../images/gsh6.png)

Unter „Plugins“ -> „Kommunikation“ -> „Google Smart Home“ können Sie Ihre verschiedenen Geräte konfigurieren (siehe Abschnitt „Konfiguration des Plugins“)

>**HINWEIS**
>
>Um vom Standalone-Modus in den Cloud-Modus zu wechseln, müssen Sie:
>- Im Plugin auf „Cloud“ umschalten und dann speichern
>- 24 Stunden warten
>- In der Google Home-App müssen Sie „testsmarthome“ (Ihre eigenständige App) entkoppeln
>- Unter „Kommunikation/Google Smart Home“ müssen Sie auf „Speichern“ klicken, um Ihre Erstkonfiguration zu übermitteln
>- Jeedom Smarthome mit Google Home verknüpfen


> **WICHTIG**
>
>Jede Änderung an der Konfiguration der an Google Home übermittelten Geräte (Hinzufügen eines Geräts, Entfernen eines Geräts, Ändern eines Befehlstyps) erfordert zwingend, dass Sie zu „Plugin -> Kommunikation -> Google Smart Home“ navigieren und anschließend die Änderungen speichern.

# Standalone-Modus

> **WICHTIG**
>
> Da Google die Benutzeroberfläche (sehr) häufig ändert, verfügen wir nicht über die personellen Ressourcen, um jedes Mal alle Screenshots neu zu erstellen. Daher kann es zu erheblichen Abweichungen zwischen den Screenshots und der Realität kommen.

> **WICHTIG**
>
> Wenn Sie den Cloud-Modus verwendet haben, dürfen Sie diesen Abschnitt auf keinen Fall ausführen!!! Fahren Sie direkt mit dem Kapitel „Konfiguration des Plugins“ fort.

> **WICHTIG**
>
> Der Standalone-Modus ist ein „Reinfall“, da man dadurch eine App bei Google im Entwicklungsmodus erstellen muss, die eine Synchronisierung erst für drei Tage nach Aktivierung des Testmodus zulässt. Beim Hinzufügen oder Bearbeiten von Geräten muss man daher den Testmodus alle drei Tage erneut aktivieren, um eine Synchronisierung durchführen zu können. Achtung: Es handelt sich hier ausdrücklich um eine Änderung der Konfiguration. Wenn Sie keine Geräte hinzufügen oder ändern, müssen Sie nichts tun – die App funktioniert ohne zeitliche Begrenzung.

> **WICHTIG**
>
> Da es sich bei der App um eine von Google entwickelte Anwendung handelt, kann Google diese jederzeit deaktivieren, entfernen oder die Regeln ändern. In diesem Fall kann Jeedom in keinem Fall für etwaige Funktionsstörungen haftbar gemacht werden.

> **WICHTIG**
>
> Damit die Anwendung(en) funktionieren, muss Ihr Jeedom unbedingt über eine HTTPS-Verbindung mit einem gültigen Zertifikat verfügen (wenn Sie ein Service Pack haben, dient der DNS-Zugang genau diesem Zweck).

Zur Erinnerung: Das Plugin ermöglicht Folgendes:

- die native Implementierung von Google für die Verwaltung vernetzter Objekte nutzen
- Jeedom-Interaktionen mithilfe von „Mit … sprechen“ nutzen

Es gibt also zwei Apps auf der Google-Seite: eine für den Google-SmartHome-Bereich und eine für die Interaktion (Sie können natürlich auch nur eine der beiden verwenden).

## Google Smart Home-App

Los geht’s [hier](https://console.actions.google.com) und klicken Sie dann auf „Add/import project“

![gsh](../images/gsh7.png)

Geben Sie dem Projekt einen Namen, ändern Sie die Standardsprache und -region und bestätigen Sie:

![gsh](../images/gsh8.png)

Wählen Sie „Home Control“ aus:

![gsh](../images/gsh9.png)

Klicken Sie auf „Smarthome“:

![gsh](../images/gsh10.png)

Klicken Sie auf „Name your Smart Home action“:

![gsh](../images/gsh11.png)

Geben Sie „test smarthome“ ein und bestätigen Sie (Schaltfläche „Save“ oben rechts):

![gsh](../images/gsh12.png)

Klicken Sie anschließend links auf „Aktionen“:

![gsh](../images/gsh13.png)

Dann „Add your first action“:

![gsh](../images/gsh14.png)

Hier muss die Ziel-URL von Jeedom angegeben werden. Diese zu erhalten ist ganz einfach: Gehen Sie in Jeedom auf die Verwaltungsseite des Plugins, wählen Sie dort den Modus „Standalone“ aus (und speichern Sie die Einstellung dabei), die URL ist diejenige, die als „Fulfillment URL“ bezeichnet wird.

![gsh](../images/gsh15.png)

Gehen Sie anschließend zu „Account linking“ (Menü auf der linken Seite):

![gsh](../images/gsh13.png)

Wählen Sie „Nein, ich möchte die Erstellung von Konten nur auf meiner Website zulassen“ und klicken Sie auf „Weiter“:

![gsh](../images/gsh16.png)


Wählen Sie „OAuth“, dann „Autorisierungscode“ und klicken Sie auf „Weiter“:

![gsh](../images/gsh17.png)

Füllen Sie anschließend die 4 Felder entsprechend der Konfigurationsseite des Plugins aus und klicken Sie dann auf „Weiter“:

![gsh](../images/gsh18.png)

> **HINWEIS**
>
> Die Felder sind:
> - zuerst die Kunden-ID
> - und dann der geheime Client
> - dann „Authorization URL“ (Achtung: Achten Sie darauf, dass Sie die URL aus dem Bereich „Smarthome“ verwenden)
> - dann „Token-URL“ (Achtung: Achten Sie darauf, dass Sie die aus dem Bereich „Smarthome“ verwenden)

Hier gibt es nichts zu tun, einfach auf „Weiter“ klicken:

![gsh](../images/gsh19.png)

Geben Sie „Toto“ ein und klicken Sie dann auf „Speichern“:

![gsh](../images/gsh20.png)

Nun muss der Homegraph-API-Schlüssel konfiguriert werden. Gehen Sie dazu auf [hier](https://console.developers.google.com/apis/dashboard), klicken Sie dann rechts auf „Bibliothek“:

![gsh](../images/gsh21.png)

> **HINWEIS**
>
> Wenn Sie noch kein Projekt haben, müssen Sie eines erstellen

Und suchen Sie nach „Homegraph“:

![gsh](../images/gsh22.png)

Klicken Sie auf „homegraphapi“, aktivieren Sie die API und klicken Sie auf „Verwalten“:

![gsh](../images/gsh23.png)

Klicken Sie links auf „Benutzername“:

![gsh](../images/gsh24.png)

Dann unter „API- und Dienst-IDs“:

![gsh](../images/gsh25.png)

Klicken Sie auf „Anmeldedaten erstellen“ und anschließend auf „API-Schlüssel“:

![gsh](../images/gsh26.png)

Kopieren Sie den generierten API-Schlüssel und fügen Sie ihn auf der Verwaltungsseite des Google Smarthome-Plugins unter „Homegraph API Google“ ein.

Letzter Schritt: Geben Sie die Projekt-ID an Jeedom weiter, damit die Verbindung verwaltet werden kann. Los geht’s! [hier](https://console.actions.google.com) und klicken Sie dann auf Ihr Projekt. Kopieren Sie die URL im Format „https://console.actions.google.com/u/0/project/monprojet-31023/overview", Die Projekt-ID befindet sich zwischen „project/“ und „/overview“. Im vorliegenden Beispiel lautet sie „monprojet-31023“. Kopieren Sie diese ID auf der Verwaltungsseite des Google Smarthome-Plugins in das Feld „Smarthome-Projekt-ID“.

So, jetzt können Sie links auf „Aktion“ klicken:

![gsh](../images/gsh27.png)

Dann im Test:

![gsh](../images/gsh28.png)

Anschließend müssen Sie sich auf einem **Android**-Smartphone (funktioniert nicht auf einem iPhone) über die **externe URL** Ihres Jeedom-Kontos anmelden. Gehen Sie anschließend in der Home-App auf „Konfigurieren oder Hinzufügen“, dann auf „Gerät konfigurieren“ und klicken Sie schließlich auf „Mit Google kompatibel“. Fügen Sie dort den oben erstellten Dienst hinzu (er beginnt mit [test]).

## JWT-Konfiguration

JWT ermöglicht es, jede Statusänderung eines Geräts automatisch an Google zu übermitteln. Dadurch wird der Status bei einer Anfrage an Google Home oder über die Google Home-App schneller angezeigt. Die Konfiguration ist nicht zwingend erforderlich. Wenn Sie jedoch das Kontrollkästchen „Status übermitteln“ aktivieren, muss dies unbedingt erfolgen, damit die Funktion ordnungsgemäß arbeitet.

Für die Konfiguration ist Folgendes erforderlich:

* los [hier](https://console.developers.google.com/iam-admin/serviceaccounts): Wenn Google Sie dazu auffordert, müssen Sie das Projekt auswählen (das, das Sie gerade oben erstellt haben).
* Klicken Sie auf „Dienstkonto erstellen“
  * Geben Sie ihm einen Namen (Sie können einen beliebigen Namen wählen, vermeiden Sie jedoch )
  * Kopieren Sie die direkt darunter generierte E-Mail-Adresse und fügen Sie sie in die Plugin-Konfiguration auf Jeedom ein (Felder: Client-E-Mail (JWT))
  * Klicken Sie auf „Erstellen“
  * Klicken Sie auf „Weiter“, ohne Änderungen vorzunehmen
  * Klicken Sie auf „Schlüssel erstellen“
    * Lassen Sie „JSON“ stehen und klicken Sie auf „OK“
  * Klicken Sie auf „OK“
  * Öffnen Sie die heruntergeladene Datei und kopieren Sie den Abschnitt „private_key“ (beginnt mit „-----BEGIN PRIVATE KEY-----“, einschließlich, und endet mit „-----END PRIVATE KEY-----\n“, einschließlich, ohne die Anführungszeichen) in die Plugin-Konfiguration auf Jeedom (Felder: Privater Schlüssel (JWT))

# Einrichtung des Plugins

Gehen Sie in Ihrem Jeedom auf „Plugins“ -> „Kommunikation“ -> „Google Smarthome“ und wählen Sie im Bereich „Geräte“ die Geräte aus, deren Daten an Google übertragen werden sollen, sowie den Gerätetyp.

![gsh](../images/gsh2.png)

> **WICHTIG**
>
> Das Plugin basiert auf den generischen Befehlstypen von Jeedom zur Steuerung Ihrer Hausautomation. Es ist daher sehr wichtig, diese korrekt zu konfigurieren. Sie können sehen, [hier](https://doc.jeedom.com/de_DE/core/4.4/types) Dokumentation zu generischen Typen

> **HINWEIS**
>
> Für den Typ „Kamera“ müssen Sie unbedingt die URL des Streams konfigurieren (wir haben nur RTSP getestet), damit es funktioniert.
> Bitte beachten Sie, dass die Kameraunterstützung derzeit noch in der Beta-Phase ist und sehr viele Ressourcen beansprucht.

## Ausstattung

An den Geräten können Sie Folgendes konfigurieren:

* Optionen:
  * Weiterleiten: Das Gerät an Google Home senden, damit es gesteuert werden kann (Achtung: Die Konfiguration der Standard-Gerätetypen muss korrekt sein)
  * Status melden: Alle Informationen zu Statusänderungen werden direkt an Google gesendet (dadurch wird vermieden, dass Google Home bei einer Informationsanfrage Jeedom abfragt). Siehe Abschnitt „JWT-Konfiguration“
  * Herausforderung [Keine, Code]: Wenn Sie sich im Code-Modus befinden, fordert Google Sie bei jeder Aktion am Gerät zur Eingabe eines Codes auf (den direkt darunter angegebenen).
* Status: Zeigt an, ob die Übertragung in Ordnung ist. Wenn der Status „NOK“ lautet, liegt das an den generischen Typen. Wenn Sie auf „NOK“ klicken, erhalten Sie Informationen zu den erforderlichen generischen Typen.
* Typ: Gibt den Gerätetyp an
* Bezeichner: Bezeichner des Geräts; falls leer, wird der Name des Geräts verwendet
* Aktion:
  * Ermöglicht die erweiterte Konfiguration des Geräts für Google Home (abhängig vom verwendeten Gerätetyp)
  * Erweiterte Gerätekonfiguration: Ermöglicht den Zugriff auf die erweiterten Einstellungsoptionen und somit die Änderung der generischen Typen
  * Ermöglicht den direkten Zugriff auf die Konfigurationsseite des Geräts

### Typ

Die Art der Geräte ist wichtig, da Google dadurch entsprechend den von Ihnen gesprochenen Sätzen reagieren kann.

> **WICHTIG**
>
> Jeedom unterstützt „Beta“-Typen, die bei Google noch nicht dokumentiert sind und daher je nach den Updates bei Google möglicherweise funktionieren oder auch nicht.

> **WICHTIG**
>
> Der Thermostat-Typ wird nur durch eine Komponente aus dem Thermostat-Plugin vollständig unterstützt; andernfalls funktioniert die Modusverwaltung möglicherweise nicht.
>
> Um den Modus an einem bestimmten Thermostattyp zu steuern, ist Folgendes erforderlich:
> - Eine Information vom Typ „Sonstiges“, die die Werte „heat“, „cool“, „off“ und „eco“ annimmt und dem Typ „generic“ zugeordnet wird: Thermostat-Modus
> - Aktionen, die Moduswechsel ausführen und ihnen den Typ „generic“ zuweisen: Thermostat-Modus
> - Außerdem muss in den Geräteeinstellungen im gsh-Plugin die Aktion dem entsprechenden Modus zugeordnet werden (Abschnitt „Configuration TemperatureSetting“)

## Szenario

Sie können außerdem im Reiter „Szenarien“ Szenarien mit Ein- und Ausschaltaktionen erstellen.

![gsh](../images/gsh3.png)

> **HINWEIS**
>
> Um ein Szenario zu starten, sagen Sie einfach „Aktiviere #Name des Szenarios#“ oder „Deaktiviere #Name des Szenarios#“.

> **HINWEIS**
>
> Beim Speichern fordert Jeedom automatisch eine Synchronisierung mit Google an. Achtung: Im Standalone-Modus sollten Sie bei einem Fehler (z. B. „Requested entity was not found“) versuchen, den Anwendungstest erneut zu starten ([hier](https://console.actions.google.com)) und klicken Sie anschließend erneut auf die Schaltfläche „Verbinden“ auf der Konfigurationsseite des Plugins. Überprüfen Sie außerdem die Konfiguration (insbesondere den OAuth-Teil) Ihrer Google-Anwendung (manchmal werden die Felder von Google gelöscht).

Jetzt müssen Sie nur noch die Geräte in der Google Home-App den Räumen zuweisen

# Häufig gestellte Fragen

>**Ich schaffe es nicht, die Verbindung im Cloud-Modus herzustellen?**
>
> Es muss überprüft werden, ob:
> - Sie befinden sich tatsächlich auf https (wenn Sie ein Service Pack haben, verwenden Sie die Jeedom-DNS-Einträge – diese sind standardmäßig gesichert)
> - Haben Sie den Google Assistant im Store aktiviert (Seite „Profile“, Registerkarte „Meine Dienste“ und dann „Einstellungen“ im Bereich „Sprachassistenten“)?
> - Sie haben das Abonnement für Sprachdienste tatsächlich abgeschlossen und dieses ist noch gültig (erforderlich ab dem 01.06.2019). Dies können Sie auf Ihrer Profilseite im Market unter dem Reiter „Meine Dienste“ einsehen.
> - Unter „Plugins“ -> „Kommunikation“ -> „Google Smart Home“ müssen Sie für die Geräte die Option „Übertragen“ auswählen, den Typ korrekt einstellen und schließlich speichern.
> - So nutzen Sie Ihre Market-Zugangsdaten richtig
> - Wenn Sie ein Let’s Encrypt-Zertifikat verwenden, vergessen Sie nicht, das Root-Zertifikat und das Zwischenzertifikat in die Zertifikatskette aufzunehmen.
> - kein „OK“-Modul (es muss unbedingt eines vorhanden sein, sonst weigert sich Google, den Link herzustellen)
> - Wenn Sie eine eigene Domain nutzen, treten möglicherweise Probleme bei der Auflösung des Domainnamens in eine IP-Adresse auf – ich habe keine Ahnung, woran das liegt. Auf der Jeedom-Seite werden die von OVH standardmäßig bereitgestellten DNS-Einträge verwendet (wir haben ohnehin keinen Einfluss darauf). Ich hatte sogar schon den Fall, dass ein Nutzer seine DNS bei OVH hatte und es dennoch unmöglich war, die Adresse auf unseren Rechnern aufzulösen…
> - Problem mit dem Smartphone: Bei bestimmten Marken ist der Browser entweder nicht auf dem neuesten Stand oder nicht standardmäßig Chrome, was zu Problemen bei der Verbindung führt.
> - Wenn das Problem trotzdem weiterhin besteht, versuchen Sie, nur ein Modul vom Typ „Beleuchtung“ zu senden.


>**Welche Befehle sind möglich?**
>
>Sprachbefehle (sowie Rückmeldungen) werden ausschließlich von Google verwaltet, das ist der [Dokumentation](https://support.google.com/googlehome/answer/7073578?hl=fr)

>**Der Assistent fordert mich auf, die Räume zuzuordnen, aber ich weiß nicht, zu welchen Geräten sie gehören.**
>
>Ja, der Assistent zeigt nicht den tatsächlichen Namen des Geräts an, sondern nur den Spitznamen. Sie müssen daher den Assistenten verlassen und zur Startseite der Haussteuerung zurückkehren. Wenn Sie dort auf das Gerät klicken, wird dessen Name angezeigt, und Sie können es anschließend einem Raum zuweisen.

>**Warum müssen jedem Gerät Räume zugewiesen werden?**
>
>Da Google dies über die API nicht zulässt, müssen Sie dies unbedingt manuell vornehmen.

>**Ich erhalte die Fehlermeldung „OpenSSL unable to sign data“**
>
>Sie müssen das Kontrollkästchen „Status übermitteln“ (in den erweiterten Einstellungen, grüne Schaltfläche mit dem Zahnrad) aktiviert haben, ohne die JWT-Konfiguration vorzunehmen

>**Beim Speichern erhalte ich die Fehlermeldung „Cant find ressource 404“**
>
>Keine Sorge, alles ist sicher gespeichert, es wurde lediglich die automatische Synchronisierung nicht durchgeführt. Um dies zu beheben, sagen Sie Ihrem Assistenten: „Meine Geräte synchronisieren“. Um dieses Problem zu beheben:
> Gehen Sie auf die nächste Seite [hier](https://console.cloud.google.com/cloud-resource-manager). Auf dieser Seite sehen Sie eine Liste aller Projekte, auch derjenigen, die auf der Google Actions-Seite nicht angezeigt werden. Löschen Sie alle nicht mehr benötigten Projekte.
> Führen Sie dann die Anleitung ab dem Schritt „Homegraph-API-Schlüssel konfigurieren“ erneut durch (Aktivierung, Schlüsselgenerierung, anschließend Jeedom von Ihrem Google-Konto trennen und die Verknüpfung erneut herstellen).


>**Sie erhalten die Fehlermeldung „Linkfehler“ oder „Parameter kann nicht aktualisiert werden“? Überprüfen Sie Ihre Verbindung im Cloud-Modus.**
>
>In Jeedom müssen Sie im Plugin Geräte hinzufügen, speichern und die Verknüpfung von Jeedom Smarthome in der Google Home-App erneut herstellen. Achtung: Es gibt auch Probleme mit der Google Home-App, bei denen Sie den Cache der App leeren müssen, damit die Verbindung funktioniert.

>**Ich erhalte die Fehlermeldung „Jeedom Smart Home ist derzeit offenbar nicht verfügbar.“ oder „Entschuldigung, ich kann keine Verbindung zu Jeedom Smart Home herstellen.“**
>
>Versuchen Sie, die Google Smart Home-App zu entkoppeln und erneut zu koppeln. Achten Sie darauf, die offizielle App zu verwenden und nicht eine [TEST]-App, falls Sie zuvor den Standalone-Modus genutzt haben. Sollte das Problem weiterhin bestehen, überprüfen Sie (insbesondere in einer Szene), ob die Ausführungszeit unter 2 Sekunden bleibt (das von Google zugelassene Maximum).

>**Beim Hinzufügen der Geräte erhalte ich Fehlermeldungen**
>
>Klicken Sie einfach auf die NOK – in einem Fenster wird Ihnen angezeigt, welche generischen Typen die Befehle der Geräte haben müssen, damit es funktioniert. Sie können sehen, [hier](https://doc.jeedom.com/de_DE/concept/generic_type) Dokumentation zu den Standardkomponenten

>**Die Geschwindigkeitsregelung eines Ventilators funktioniert nicht**
>
>Nach einer Analyse stellt sich heraus, dass Google bei einer Änderung der Geschwindigkeit keinen Befehl sendet. Man muss also abwarten, bis Google das Problem behebt.

>**Ich erhalte einen 404-Fehler bei der Verknüpfung mit Google Home**
>
>Es handelt sich um einen Fehler in der Google Home-App. Um das Problem zu beheben, können Sie versuchen, den Cache der Google Home-App zu leeren, oder beim Anmelden die Anmeldeseite im Browser statt in der Google Home-App öffnen lassen.
