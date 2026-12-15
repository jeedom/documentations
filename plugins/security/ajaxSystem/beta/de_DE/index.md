# Ajax-System

## Konfiguration

>**WICHTIG**
>

Um Echtzeitdaten zu erhalten, muss Ihr Jeedom UNBEDINGT von außen über eine externe Zugriffs-URL per HTTPS mit einem gültigen Zertifikat erreichbar sein

Die Konfiguration des Plugins ist sehr einfach und erfolgt in zwei Schritten:

- Einrichtung der Verbindung zwischen Ihrem Jeedom und Ihrer Alarmanlage,
- Hinzufügen einer Freigabe per E-Mail zur Weiterleitung von Ereignissen.

>**WICHTIG**
>
>Ein wichtiger Punkt: Ajax sendet bei Auslösung eines Alarms keinen allgemeinen Alarm, sondern meldet den Status des Sensors, der den Alarm ausgelöst hat (Ereignisbefehl).

## Kompatibilität

Hier finden Sie [hier](https://compatibility.jeedom.com/index.php?v=d&p=home&plugin=ajaxSystem) Liste der mit dem Plugin kompatiblen Module.

### Verbindungskonfiguration

Um die Verbindung zwischen Ihrem Jeedom und Ihrer Ajax-Alarmanlage herzustellen, gehen Sie zu „Plugin“ -> „Plugin-Verwaltung“ -> „Ajax System“ und klicken Sie dann auf „Verbinden“. Geben Sie dort Ihre Ajax-Anmeldedaten ein und klicken Sie auf „Bestätigen“.

>**WICHTIG**
>
>Wenn Sie ein Geschäftskonto haben, dürfen Sie dieses auf keinen Fall hier verwenden; Sie müssen unbedingt ein einfaches Benutzerkonto nutzen.

>**HINWEIS**
>
> Jeedom speichert Ihre Ajax-Anmeldedaten unter keinen Umständen: Das Passwort wird niemals im Klartext übertragen (es wird lediglich sein SHA-256-Hash gesendet, wie von Ajax vorgeschrieben), und die Anmeldedaten werden lediglich für die erste Anfrage an Ajax verwendet, um die Zugriffstoken (_access token_) und Aktualisierungstoken (_refresh token_) zu erhalten. Mit dem Refresh-Token lässt sich ein neues Zugriffstoken abrufen, das nur wenige Stunden gültig ist.

>**HINWEIS**
>
> Sobald die Verbindung hergestellt ist, laufen alle Anfragen über unsere Jeedom-Cloud. Die Cloud speichert jedoch zu keinem Zeitpunkt Ihr Zugriffstoken, sodass es nicht möglich ist, allein über die Jeedom-Cloud auf Ihre Alarmanlage einzuwirken. Für jede Aktion ist zwingend die Kombination aus Ihrem Jeedom-Zugriffstoken und einem Schlüssel erforderlich, der ausschließlich unserer Cloud bekannt ist.

### Zwei-Faktor-Authentifizierung (2FA)

Wenn die Zwei-Faktor-Authentifizierung für Ihr Ajax-Konto aktiviert ist, geben Sie zusätzlich im Feld **2FA-Code** des Anmeldefensters den 6-stelligen Code ein, der von Ihrer Authentifizierungs-App (Google Authenticator, Authy…) angezeigt wird. Geben Sie ihn als Letztes ein: Er ändert sich alle 30 Sekunden.

Der Code wird nur einmal verwendet, und zwar beim Einloggen. Er wird nicht gespeichert: Jeedom arbeitet anschließend mit dem von Ajax bereitgestellten Aktualisierungstoken. Sie müssen nur dann einen neuen Code eingeben, wenn Sie das Plugin erneut verbinden müssen.

### Verbindungsdauer

Ajax begrenzt die Dauer jeder Verbindung ab dem Zeitpunkt, an dem Sie auf „Anmelden“ klicken:

- **ohne Zwei-Faktor-Authentifizierung: 7 Tage**,
- **mit Zwei-Faktor-Authentifizierung (2FA-Code wird bei der Anmeldung eingegeben): 1 Jahr**.

Jeedom speichert Ihr Ajax-Passwort nicht und kann sich daher nicht automatisch erneut anmelden. Nach Ablauf der Sitzung erscheint eine Meldung im Benachrichtigungscenter von Jeedom: Sie müssen lediglich in den Einstellungen des Plugins erneut auf „Anmelden“ klicken. Wir empfehlen daher, die Zwei-Faktor-Authentifizierung für das von Jeedom verwendete Ajax-Konto zu aktivieren.

>**TIPP**
>
>Sie können in der Ajax-App auch einen speziellen Benutzer für Jeedom anlegen (einfaches Benutzerkonto, Rechte auf das Nötigste beschränkt) und diesen zur Verbindung mit dem Plugin verwenden. So halten Sie Ihr Hauptkonto von Jeedom getrennt.

>**WICHTIG**
>
>Nach mehreren fehlgeschlagenen Anmeldeversuchen sperrt Ajax das Konto vorübergehend. Warten Sie in diesem Fall bitte einige Minuten, bevor Sie es erneut versuchen.

### Konfiguration der Ereignisübermittlung

Über die Ajax-App muss Folgendes erfolgen:

- Gehen Sie zum Hub und dann
- In den Einstellungen (kleines Zahnrad oben rechts) gehen Sie auf „Benutzer“ und
- Dort den Benutzer hinzufügen: `ajax@jeedom.com`.

>**HINWEIS**
>
>Die Einladung bleibt weiterhin in der Warteschlange – das ist normal.

## Ausstattung

Sobald Sie die Konfiguration unter „Plugin“ -> „Plugin-Verwaltung“ -> „Ajax System“ vorgenommen haben, müssen Sie nur noch die Synchronisierung starten. Jeedom erstellt dann automatisch alle Ajax-Geräte, die mit Ihrem Ajax-Konto verknüpft sind.

Die Synchronisierung läuft im Hintergrund ab: Die Seite wird am Ende neu geladen. Die Jeedom-Cloud begrenzt die Anzahl der Anfragen pro Minute; bei einer großen Anlage kann die Synchronisierung diese Grenze erreichen. In diesem Fall wartet sie 60 Sekunden, bevor sie fortfährt, und kann daher einige Minuten dauern. Wenn Sie die Seite verlassen, wird der Vorgang fortgesetzt und ein eventueller Fehler wird im Nachrichtencenter und im Protokoll angezeigt. `ajaxSystem`.

### Bewegungsmelder

Eine kleine Besonderheit des Bewegungsmelders: Er meldet die Bewegungserkennung nicht ständig. Tatsächlich meldet er sie nur, wenn der Alarm aktiv ist und über den Befehl „Ereignis“.

### Öffnungssensor

Für ihn kein Problem: Sie erhalten in Echtzeit Informationen darüber, ob Fenster und Türen offen oder geschlossen sind.
