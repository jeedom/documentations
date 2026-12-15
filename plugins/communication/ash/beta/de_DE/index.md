# Alexa-SmartHome-Plugin

Informationen zum automatischen Senden von Statusänderungen an Alexa finden Sie unter
[Automatischer Versand von Berichten](state-reporting.md).

Dieses Plugin ermöglicht die Verbindung zwischen Ihrem Jeedom und Alexa

Es kann über einen von Jeedom bereitgestellten Cloud-Dienst betrieben werden.

> **Wichtig**
>
> Für das Plugin ist ein Abonnement für Sprachdienste erforderlich. Sie können Ihr Abonnement verwalten [hier](https://www.jeedom.com/market/index.php?v=d&p=profils#services)

> **Wichtig**
>
> AMAZON schreibt vor, dass Ihr Jeedom über HTTPS erreichbar sein muss (das Plugin funktioniert nicht über HTTP) und über ein gültiges Zertifikat verfügen muss (also kein selbstsigniertes Zertifikat).
>
> Dank der Service Packs „Power“ oder „Ultimate“ ist Ihr Jeedom über HTTPS erreichbar.
> Wenn Sie über ein Community Service Pack verfügen, müssen Sie selbst ein von einer Zertifizierungsstelle ausgestelltes SSL-Zertifikat installieren (z. B. Let's Encrypt, ...).

> **Wichtig**
>
> Das Plugin unterstützt keine Geräte mit Doppelfunktion (2 Ausgänge, wie bei bestimmten Fibaro-Z-Wave-Modulen). Man muss unbedingt zwei virtuelle Ausgänge verwenden, um dies aufzuteilen.

# Einrichtung der Verbindung zu Alexa

> **WICHTIG**
>
> Es ist wichtig, die folgenden Schritte in der angegebenen Reihenfolge durchzuführen!!!

## Market-Konfiguration

Nach der Installation des Plugins müssen Sie lediglich den Konfigurationsbereich des Plugins aufrufen und dann auf „Konfiguration an den Market senden“ klicken.

## Alexa-Einrichtung

Sobald der Dienst ordnungsgemäß aktiv ist, muss man in der Alexa-App oder auf der [Website](https://alexa.amazon.fr/spa/index.html) Gehen Sie in den Bereich „Skills“, suchen Sie den Skill „Jeedom“ und aktivieren Sie ihn. Dort werden Sie nach Anmeldedaten gefragt; geben Sie die Anmeldedaten aus dem Market ein (Achtung: Geben Sie unbedingt Ihre Market-Anmeldedaten ein und nicht die Ihres Jeedom).

> **WICHTIG**
>
> Wenn Sie eine Fehlermeldung erhalten, die besagt, dass Ihr Passwort oder Ihr Benutzername falsch ist, müssen Sie Folgendes tun:
> - Überprüfen Sie, ob Amazon Alexa im Market aktiv ist
> - Falls dies der Fall ist, sind Sie sich sicher, dass Ihre Anmeldedaten korrekt sind (bitte beachten Sie die Groß- und Kleinschreibung)?
> - Falls dies der Fall ist, ändern Sie Ihr Passwort im Market und in den Einstellungen des Sprachassistenten-Dienstes (Seite „Profile“ im Market, Registerkarte „Meine Dienste“) und speichern Sie die Änderungen.

> **WICHTIG**
>
>Jede Änderung an der Konfiguration der an Alexa übermittelten Geräte (Hinzufügen eines Geräts, Entfernen eines Geräts, Ändern eines Befehlstyps) erfordert zwingend, dass Sie zu „Plugin -> Kommunikation -> Alexa“ navigieren, dort die Änderungen speichern und in der Alexa-App eine erneute Erkennung durchführen.

## Einrichtung des Plugins

Mit dem Plugin können Geräte oder Szenen an Alexa übertragen werden. Es muss angegeben werden, welche Geräte oder Szenen an Alexa übertragen werden sollen.
Gehen Sie auf Ihrem Jeedom zu „Plugin“ -> „Kommunikation“ -> „Alexa“.

Die standardmäßig geladene Registerkarte betrifft die zu übertragenden Geräte: In diesem Bereich müssen Sie die Geräte auswählen, die an Alexa übertragen werden sollen, sowie den Typ (eine Kategorie für Alexa) des Geräts (dieser Typ unterscheidet sich von den generischen Jeedom-Typen, die für Befehle gelten). Weitere Details zu den Alexa-Kategorien finden Sie unter [hier](https://developer.amazon.com/fr-FR/docs/alexa/device-apis/alexa-discovery.html#display-categories))

> **WICHTIG**
>
> Das Plugin basiert auf den generischen Befehlstypen von Jeedom zur Steuerung Ihrer Hausautomation. Es ist daher sehr wichtig, diese korrekt zu konfigurieren. Sie können sehen, [hier](https://doc.jeedom.com/de_DE/core/4.2/types) Erläuterungen zu den generischen Typen

> **WICHTIG**
>
> Es sind MINDESTENS zwei Modi erforderlich, sonst lehnt Amazon die Konfiguration ab und es wird nichts mehr synchronisiert.

Sie können außerdem auf der Registerkarte „Szenen“ Szenen mit Ein- und Ausschaltaktionen erstellen.

> **WICHTIG**
>
> Wenn Sie keine Geräte senden (kein „OK“ in der Geräteliste des Alexa-Plugins), betrachtet Amazon dies als Fehler und greift auf die letzte bekannte Konfiguration zurück. Wenn Sie also alles löschen und keine Geräte senden, greift Amazon auf die letzte bekannte Konfiguration zurück und lässt somit alles wieder erscheinen.

# Häufig gestellte Fragen

>**Ich habe gelesen, dass für das Plugin ein Abonnement erforderlich ist. Warum?**
>
> Es ist ganz einfach: Jeedom ist eine nicht-cloudbasierte Lösung (das heißt, alles befindet sich bei Ihnen zu Hause – es gibt keinen Server auf unserer Seite für Ihr Jeedom), aber Alexa kann Anfragen für einen Skill nur an einen einzigen Server senden. Wir waren daher gezwungen, einen Server einzurichten, der alle Anfragen von Alexa empfängt und an Ihr Jeedom weiterleitet. Leider fallen für diesen Server (zusätzlich zu den Entwicklungs- und Wartungskosten) Mietkosten auf unserer Seite an. Aus diesem Grund wird es ein Abonnement für den Dienst „Sprachassistent“ geben, das sowohl Amazon als auch Google abdeckt (macht euch keine Sorgen wegen des Preises – er wird minimal sein; das Ziel ist lediglich, die Serverkosten zu decken).

>**Muss ich „ein“ oder „aus“ sagen, um die Rollläden zu öffnen bzw. zu schließen?**
>
> Das ist normal. Alexa unterstützt aus Sicherheitsgründen keine Geräte vom Typ „Öffnen/Schließen“. Man muss ihr also vorgaukeln, dass es sich um eine Lampe handelt. Dank der Routinen kannst du jedoch „Öffnen“ oder „Schließen“ sagen.

>**Alexa sagt mir „Das Gerät reagiert nicht“, obwohl die Aktion erfolgreich ausgeführt wurde**
>
> Überprüfen Sie Ihre generischen Typen. Alexa benötigt UNBEDINGT eine Statusrückmeldung, sonst meldet sie, dass das Gerät nicht reagiert. Achten Sie auch auf die Verzögerung bei der Ausführung der Aktion – ist diese zu lang, erhalten Sie die Meldung, dass das Gerät nicht reagiert.

>**Beim Verbinden tritt ein Fehler auf (es handelt sich jedoch nicht um ein Problem mit dem Passwort oder dem Benutzernamen)**
>
>Wenn bei der Verknüpfung mit Jeedom ein Fehler auftritt, liegt das wahrscheinlich daran, dass Sie vor der Verknüpfung noch keine Geräte hinzugefügt oder übertragen haben. Um dies zu beheben, gehen Sie zu Plugins -> Kommunikation -> Alexa, markieren Sie mindestens ein Gerät, das übertragen werden soll, und speichern Sie die Änderungen (überprüfen Sie, ob der Gerätestatus „OK“ lautet; sollte er „NOK“ lauten, klicken Sie auf „NOK“, um den Grund zu erfahren, oder informieren Sie sich in Jeedom über die generischen Typen). Führen Sie anschließend die Verknüpfung erneut durch.

>**Beim Hinzufügen der Geräte erhalte ich Fehlermeldungen**
>
>Klicken Sie einfach auf die NOK – ein Fenster zeigt Ihnen dann an, welche generischen Typen für die Steuerung der Geräte erforderlich sind, damit alles funktioniert. Sie können sehen, [hier](https://doc.jeedom.com/de_DE/concept/generic_type) Dokumentation zu den Standardkomponenten

>**Das Hinzufügen von Geräten/Szenen wird in der Alexa-App nicht angezeigt**
>
> Man benötigt:
> - Alle meine verbundenen Geräte (grünes OK) über das Alexa-Plugin gelöscht
> - ordnungsgemäß sichern
> - „Alle meine Jeedom-Geräte, die in der Rubrik ‚Smart Home‘ auf Alexa.amazon.com (oder in der App) sichtbar sind, wurden ‚vergessen‘“
> - Unter „Plugins“ -> „Plugin-Verwaltung“ dann „Alexa“ und dort auf „Konfiguration an den Market senden“ klicken
> - Eine Erkennung über Alexa durchführen
> - die Geräte zurückgeben
> - Erkennung über Alexa erneut durchführen
