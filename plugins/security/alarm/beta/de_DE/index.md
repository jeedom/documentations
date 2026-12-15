# Alarm-Plugin

Das Plugin „Alarm“ ermöglicht es Jeedom, ein echtes Alarmsystem für die Hausautomation zu nutzen, das sehr einfach zu bedienen und zu konfigurieren ist.

## Einrichtung des Plugins

Nachdem Sie das Plugin heruntergeladen haben, müssen Sie es lediglich aktivieren – es sind keine weiteren Einstellungen erforderlich.

## Unmittelbarer Begriff

Dies ist ein sehr wichtiger Aspekt des Plugins „Alarm“, und es ist äußerst wichtig, ihn genau zu verstehen. Vereinfacht ausgedrückt ist es so, als hätten Sie zwei Alarme: den ersten – den Sofortalarm, der die Auslöseverzögerungen nicht berücksichtigt (Achtung: Er berücksichtigt jedoch die Aktivierungsverzögerungen) – und einen zweiten Alarm, der die Auslöseverzögerungen berücksichtigt.

**Warum dieser unmittelbare Begriff?**

Mit diesem sofortigen Konzept lassen sich ganz bestimmte Aktionen auslösen. Ein Beispiel: Sie kommen nach Hause und haben die Alarmanlage nicht deaktiviert. Bevor die Sirene ausgelöst wird, kann es sinnvoll sein, eine Ansage abzuspielen, die daran erinnert, die Alarmanlage zu deaktivieren. Wenn dies nicht innerhalb einer Minute geschieht (die Aktivierungsverzögerung beträgt also 1 Minute), wird die Sirene ausgelöst.

Dieser Begriff taucht in verschiedenen Arten von Aktionen auf; jeweils wird das Prinzip näher erläutert.

## Ausstattung

Die Konfiguration der Alarmgeräte ist über das Menü „Plugin => Sicherheit“ zugänglich.

Sobald Sie einen Alarm hinzugefügt haben, erhalten Sie Folgendes:

-   **Name des Alarmgeräts**: Name Ihres Alarmgeräts,
-   **Übergeordnetes Objekt**: Gibt das übergeordnete Objekt an, zu dem das Gerät gehört,
-   **Kategorie**: Die Kategorie des Geräts (allgemeine Sicherheit bei einer Alarmanlage),
-   **Aktivieren**: Damit können Sie Ihre Geräte aktivieren,
-   **Sichtbar**: Macht Ihre Geräte auf dem Dashboard sichtbar,
-   **Ständig aktiv**: Gibt an, dass der Alarm ständig aktiv ist (z. B. bei einem Brandmelder),
-   **Sichtbare Aktivierung**: Hiermit können Sie festlegen, ob die Aktivierungssteuerung der Alarmanlage auf dem Widget sichtbar sein soll oder nicht,
-   **Aktueller Status sichtbar**: Ermöglicht es, den aktuellen Status des Alarms anzuzeigen (Erläuterung siehe unten),
-   **Alarmzustand und -status protokollieren**: Legt fest, ob der Alarmzustand und der Alarmstatus protokolliert werden sollen oder nicht.
-   **Zonen trennen**: Damit können die Zonen hinsichtlich der Alarmierung voneinander unabhängig gemacht werden. Normalerweise ignoriert das Plugin die anderen Zonen, wenn eine Zone einen Alarm auslöst. Durch die Trennung der Zonen werden die Aktionen für die anderen Zonen wiederholt, die einen Alarm auslösen.
-   **Automatische Rückstellung**: Bei einer Auslösung wird die gesamte Alarmanlage zurückgesetzt, um nachfolgende Auslösungen zu verhindern (normalerweise erfolgt keine Rückstellung, solange keine Szenario- oder manuelle Aktion dazu erfolgt ist).
-   **Sofortmaßnahmen nicht ausführen, wenn der Sensor keine Verzögerungszeit hat**: Weist den Alarm an, die Sofortmaßnahmen nicht auszuführen, wenn der Sensor keine Auslöseverzögerung hat; der Alarm führt daher nur die Maßnahmen aus

> **Tipp**
>
> Für jede Aktion kann festgelegt werden, in welchem Modus sie ausgeführt werden soll oder ob sie in allen Modi ausgeführt werden soll

## Zonen

Hauptteil der Alarmanlage. Hier konfigurieren Sie die verschiedenen Zonen und die Maßnahmen (sofortige und zeitverzögerte pro Zone; beachten Sie, dass es auch möglich ist, diese global zu konfigurieren), die im Falle einer Auslösung ergriffen werden sollen. Ein Bereich kann sowohl volumetrisch (z. B. für den Tag) als auch perimetrisch (für die Nacht) sein oder auch bestimmte Bereiche des Hauses umfassen (Garage, Schlafzimmer, Nebengebäude …​).

Über eine Schaltfläche oben rechts können Sie so viele hinzufügen, wie Sie möchten.

> **Tipp**
>
> Sie können den Namen des Bereichs bearbeiten, indem Sie auf dessen Namen klicken (neben der Beschriftung „Name des Bereichs“).

Eine Zone besteht aus verschiedenen Elementen: - Auslöser, - Sofortaktion, - Aktion.

## Auslöser

Ein Auslöser ist ein binärer Befehl, der bei einem Wert von 1 den Alarm auslöst. Es ist möglich, den Auslöser umzukehren, sodass der Zustand 0 des Sensors den Alarm auslöst, indem Sie „Umkehren“ auf „JA“ setzen. Sobald Sie Ihren Auslöser ausgewählt haben, können Sie eine Aktivierungsverzögerung in Minuten festlegen (es ist nicht möglich, einen Wert unter einer Minute einzustellen). Diese Verzögerung ermöglicht es beispielsweise, wenn Sie den Alarm vor dem Verlassen Ihres Hauses aktivieren, dass der Alarm erst nach einer Minute ausgelöst wird (damit Sie Zeit haben, das Haus zu verlassen). Ein weiterer Fall: Bestimmte Bewegungsmelder bleiben für eine gewisse Zeit im ausgelösten Modus (Wert 1), auch wenn keine Bewegung erkannt wird, beispielsweise 4 Minuten. Daher ist es ratsam, die Aktivierung dieser Sensoren um 4 oder 5 Minuten zu verzögern, damit der Alarm nicht unmittelbar nach der Aktivierung ausgelöst wird. Dann gibt es noch die Auslöseverzögerung: Im Gegensatz zur Aktivierungsverzögerung, die nur einmal bei der Aktivierung des Alarms zum Tragen kommt, wird diese nach jeder Auslösung eines Sensors angewendet. Der Ablauf ist wie folgt: Bei Auslösung des Sensors (Türöffnung, Anwesenheitserkennung) löst der Alarm, sofern die Aktivierungsverzögerungen bereits abgelaufen sind, die Sofortmaßnahmen aus, wartet jedoch, bis die Auslöseverzögerung abgelaufen ist, bevor er die Maßnahmen auslöst. Schließlich gibt es die Schaltfläche „Umkehren“, mit der Sie den Auslösezustand des Sensors umkehren können (0 statt 1).

Es gibt außerdem die Einstellung **Haltezeit**, mit der Sie eine Haltezeit für den Auslöser festlegen können, bevor der Alarm ausgelöst wird. Beispiel: Wenn Sie einen Rauchmelder haben, der gelegentlich Fehlalarme auslöst, können Sie eine Verzögerung von 2 Sekunden festlegen. Bei Auslösung des Alarms wartet Jeedom 2 Sekunden ab und überprüft, ob der Rauchmelder weiterhin Alarm auslöst; ist dies nicht der Fall, wird der Alarm nicht ausgelöst.

Ein kleines Beispiel zum besseren Verständnis: Beim ersten Auslöser (*\[Wohnzimmer\]\[Auge\]\[Anwesenheit\]*) habe ich hier eine Aktivierungsverzögerung von 5 Minuten und eine Auslöseverzögerung von 1 Minute. Das bedeutet, dass, wenn ich den Alarm aktiviere, in den ersten 5 Minuten aufgrund dieses Sensors keine Auslösung des Alarms stattfinden kann. Nach Ablauf dieser 5 Minuten wartet der Alarm, falls der Sensor eine Bewegung erkennt, 1 Minute (damit ich Zeit habe, den Alarm zu deaktivieren), bevor die Aktionen ausgelöst werden. Hätte ich sofortige Aktionen festgelegt, wären diese sofort ausgelöst worden, ohne das Ende der Aktivierungsverzögerung abzuwarten; die nicht sofortigen Aktionen hätten danach stattgefunden (1 Minute nach den sofortigen Aktionen).

### Sofortmaßnahmen

Wie oben beschrieben, handelt es sich hierbei um Aktionen, die sofort nach dem Auslösen gestartet werden, ohne die Auslöseverzögerung zu berücksichtigen (wobei die Aktivierungsverzögerung jedoch berücksichtigt wird). Sie müssen lediglich den gewünschten Aktionsbefehl auswählen und anschließend entsprechend diesem die Ausführungsparameter eingeben.

> **Hinweis**
>
> Wenn mehrere Zonen nacheinander ausgelöst werden, werden nur die Sofortmaßnahmen der zuerst ausgelösten Zone ausgeführt.

## Modi

Die Modi lassen sich recht einfach konfigurieren; man muss lediglich die aktiven Zonen je nach Modus angeben.

> **Tipp**
>
> Sie können den Modus umbenennen, indem Sie auf dessen Namen klicken (neben der Beschriftung „Modusname“). Bitte beachten Sie: Wenn Sie einen Modus umbenennen, müssen Sie unbedingt die Szenarien und Geräte überprüfen, die den alten Namen verwenden, und diese auf den neuen Namen umstellen.

> **Hinweis**
>
> Wenn Sie einen Modus umbenennen, müssen Sie im Alarm-Widget erneut auf den betreffenden Modus klicken, damit die Änderung vollständig übernommen wird (ansonsten bleibt Jeedom im alten Modus).

> **Wichtig**
>
> Sie müssen unbedingt mindestens einen Modus erstellen und ihm Zonen zuweisen, sonst funktioniert Ihre Alarmanlage nicht.

## Aktivierung OK

In diesem Abschnitt können Sie die Maßnahmen festlegen, die nach Auslösen des Alarms zu ergreifen sind. Auch hier finden Sie den Begriff „sofort“, der die Maßnahmen bezeichnet, die unmittelbar nach dem Scharfschalten des Alarms zu ergreifen sind; danach folgen die Auslösemaßnahmen, die nach Ablauf der Auslösefristen ausgeführt werden.

Im vorliegenden Beispiel schalte ich beispielsweise eine Lampe rot ein, um anzuzeigen, dass die Aktivierung erfolgreich war, und schalte sie wieder aus, sobald die Aktivierung abgeschlossen ist (da sich normalerweise niemand mehr im Alarmbereich befindet – andernfalls würde der Alarm ausgelöst werden).

> **Wichtig**
>
> OK-Aktivierungsaktionen berücksichtigen keine Aktivierungsverzögerungen. Wenn für die Aktivierung eines Öffnungssensors eine Verzögerung eingestellt ist, werden die Aktivierungsaktionen auch dann ausgeführt, wenn Ihre Tür bereits geöffnet ist.

## Aktivierung deaktiviert

Diese Aktionen werden ausgeführt, wenn ein Sensor nach Auslösung des Alarms oder nach Ablauf der Aktivierungszeit eines Sensors ausgelöst wird, sofern sich dieser im Alarmzustand befindet

Hier können Sie auch Aktionen hinzufügen, die bei der Wiederaufnahme der Überwachung eines Sensors ausgeführt werden sollen

## Auslösung

Hier können Sie die allgemeinen Aktionen konfigurieren, die bei Auslösung eines Alarms ausgeführt werden sollen. Sie müssen keine hinzufügen, wenn Sie bereits zonenbezogene Aktionen konfiguriert haben.

## Deaktivierung OK

Diese Aktionen werden ausgeführt, wenn die Alarmanlage deaktiviert ist und kein Alarm ausgelöst wurde. Beispiel: Sie kommen nach Hause, beim Öffnen der Tür wird der Alarm ausgelöst, aber Sie haben für den Sensor eine Auslöseverzögerung eingestellt und schalten den Alarm vor Ablauf dieser Verzögerung aus – dann werden die Deaktivierungsaktionen „OK“ ausgeführt. Hätten Sie den Alarm hingegen erst nach Ablauf der Auslöseverzögerung ausgeschaltet, wäre dies nicht der Fall gewesen.

## Zurücksetzen

In diesem Abschnitt können Sie festlegen, welche Aktionen ausgeführt werden sollen, wenn der Alarm ausgelöst und anschließend deaktiviert wird. Auch hier gibt es sofortige und verzögerte Aktionen. Hier ein Beispiel: Sie kommen nach Hause, die Aktivierungsfristen sind bereits abgelaufen, doch beim Öffnen der Tür wird der Alarm ausgelöst. Wenn Sie den Alarm deaktivieren (vor Ablauf der Auslösefristen), werden die sofortigen Rücksetzaktionen ausgeführt, nicht jedoch die normalen Rücksetzaktionen. Wenn Sie den Alarm nach Ablauf der Auslösefristen deaktivieren, werden sowohl die sofortigen als auch die normalen Rücksetzaktionen ausgeführt.

## Häufig gestellte Fragen

>**Welche Tags sind möglich?**
>
> Mögliche Tags sind:
>
> - #Modus#: Name des aktuellen Modus
> - #alarm_trigger#: Name des Befehls, der den Alarm ausgelöst hat
> - #zone#: Name des Bereichs, aus dem der Befehl stammt, der den Alarm ausgelöst hat

>**Wie setzt man eine Daueralarmanlage zurück?**
>
>Klicken Sie einfach auf einen der Alarmmodi (auch auf den aktiven).

>**Kann man die Verzögerungszeiten in Sekunden angeben?**
>
>Dies ist bei der „Auslöseverzögerung“ möglich (hier müssen Dezimalzahlen eingegeben werden, z. B. 0,5 für 30 Sekunden), nicht jedoch bei der „Aktivierungsverzögerung“ (bei diesem Parameter dürfen keine Dezimalzahlen eingegeben werden).

>**Ich verstehe das nicht, meine Alarmanlage funktioniert nicht**
>
>Stellen Sie sicher, dass der Alarm über einen Aktivmodus verfügt
