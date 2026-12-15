# Plugin „Notification Manager“

Mit diesem Plugin lassen sich Benachrichtigungen verwalten (Wiederholung bei Fehlern, Textgenerierung usw.).

# Einrichtung des Plugins

Nach dem Herunterladen des Plugins müssen Sie es lediglich aktivieren; es sind keine weiteren Einstellungen erforderlich.

# Konfiguration der Geräte

## Ausstattung

Die Konfiguration der **Notification Manager**-Geräte ist über das Menü „Plugins → Kommunikation“ zugänglich. Hier finden Sie die Konfiguration Ihres Geräts:

- **Name des Melders**: Name des Geräts.
- **Übergeordnetes Objekt**: Gibt das übergeordnete Objekt an, zu dem das Gerät gehört.
- **Aktivieren**: Damit können Sie Ihre Geräte aktivieren.
- **Sichtbar**: Macht Ihre Geräte auf dem Dashboard sichtbar.

## Bestellung

Hier können Sie Benachrichtigungsbefehle hinzufügen. Für jeden Benachrichtigungsbefehl können Sie festlegen, welche Befehle vom Typ „Nachricht“ in welcher Prioritätsreihenfolge verwendet werden sollen.

![Übersicht über den Benachrichtigungsmanager](../images/notifmanager1.png)

Sie haben folgende Optionen:

- **Ausführungstest**: Ermöglicht das Hinzufügen eines Tests vor der Ausführung der Benachrichtigung. Ist der Test falsch, führt das Plugin keine Aktion aus; ist er wahr, führt es die Benachrichtigungen in der Reihenfolge ihrer Priorität aus, bis eine funktionierende gefunden wird. Ist das Feld leer, wird der Test ignoriert.

> **HINWEIS**
>
> In der Benachrichtigung finden Sie außerdem einen Test pro Befehl.

> **WICHTIG**
>
> Das Plugin unterstützt keine Umbenennung von Benachrichtigungsbefehlen. Wenn Sie den Namen eines Benachrichtigungsbefehls ändern möchten, müssen Sie alle Szenarien und Geräte, in denen dieser verwendet wird, durchgehen, um die Änderung zu übernehmen.


**Einfaches Beispiel**

*Sie können zunächst einen Befehl vom Typ „Slack“ und anschließend einen Befehl vom Typ „SMS“ festlegen. Falls der Versand über Slack nicht funktioniert, wird die Nachricht per SMS versendet.*

**Komplexeres Beispiel**

*Sie können einen Slack-Befehl und einen SMS-Befehl an erster Stelle einfügen (im selben Feld, getrennt durch ``&&``), dann E-Mail. Das Plugin versendet die Nachricht zunächst über Slack und per SMS; sollten beide Kanäle nicht funktionieren, wird die Benachrichtigung per E-Mail versendet.*

# Textgenerierung

Das Plugin bietet außerdem die Möglichkeit, Texte zu generieren, damit die Nachrichten nicht immer identisch sind. Das System funktioniert genauso wie bei den Interaktionen:

- ``[Coucou|Salut] ca va ?`` gibt entweder „*Hallo, wie geht’s?*“ oder „*Hey, wie geht’s?*“ zurück

# Bedingter Text

Es ist auch möglich, bedingten Text in der folgenden Form einzufügen: ``{(test) ? vrai : faux}``.

> **WICHTIG**
>
> Die Bedingung muss unbedingt in Klammern gesetzt werden.

Hier ist ein Beispiel für den morgendlichen Wetterbericht mit bedingten Texten und Textgenerierung:

``[Bonjour|Salut|Coucou] [j'espères que tu as bien dormi ?|bien dormi ?|ça va ?]. [Aujourd'hui il fera|Aujourd'hui le temps sera|La météo annonce] #[Maison][Météo][Condition]# [et la température sera de|avec] {(#[Maison][Météo][Température Max]# < 6) ? [oula il va faire froid|oula il caille]: } #[Maison][Météo][Température Max]# degrés.``

# Häufig gestellte Fragen

>**Unterstützt das Plugin „ask“?**
>
>Ja, das Plugin unterstützt „ask“.
