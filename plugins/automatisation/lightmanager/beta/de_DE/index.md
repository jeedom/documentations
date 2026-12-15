# Light Manager (Lichtsteuerung)

## Beschreibung

Mit diesem Plugin können Sie das Licht je nach Anwesenheit einer Person und der Außenhelligkeit ein- oder ausschalten. Es kann die Verzögerungszeit nach dem Ausbleiben von Bewegung steuern. Außerdem verfügt es über eine Ausschaltverzögerung, damit das Licht nicht zu früh ausgeschaltet wird, wenn Sie es manuell eingeschaltet haben und keine Bewegung festgestellt wird.

## Konfiguration

Das Plugin erfordert keine spezielle Konfiguration.

## Ausstattung

### Allgemeines

Hier legen Sie den Namen des Geräts fest, ob es aktiv ist oder nicht, die Sichtbarkeit...

### Beleuchtung

Hier muss der Befehl zum Einschalten, Ausschalten und Abfragen des Status der Leuchte eingegeben werden. Dieses Plugin funktioniert nur mit Leuchten, die eine binäre Statusrückmeldung (ein oder aus) liefern.

### Bewegung

Hier richten Sie Ihre Bewegungsmelder ein – Sie können so viele davon einrichten, wie Sie möchten.

### Helligkeit

Sie stellen Ihren Helligkeitssensor sowie den Schwellenwert für das Einschalten des Lichts ein. Es können mehrere Sensoren verwendet werden. In diesem Fall schaltet sich das Licht bei einer Bewegung ein, sobald einer der Sensoren den Schwellenwert unterschreitet.

>**HINWEIS**
>
>Sie können das Plugin auch so einstellen, dass es stattdessen den niedrigsten Helligkeitswert der letzten X Minuten abruft. Beachten Sie jedoch, dass in diesem Fall die Helligkeitssteuerung unbedingt protokolliert werden muss.

### Verzögerung

Hier können Sie:

- Die Zeit bis zum Ausschalten festlegen, wenn keine Bewegung mehr festgestellt wird,
- Entkoppeln aktivieren oder nicht, wenn sich das Licht nicht im erwarteten Zustand befindet (jemand hat es eingeschaltet),
- Die Zeitspanne, bis das Plugin die Steuerung der Beleuchtung wieder übernimmt.

Bei den letzten beiden Parametern ist der Fall recht einfach: Jemand schaltet das Licht ein, geht am Sensor vorbei und geht dann weg; nach XX Sekunden meldet der Sensor, dass niemand mehr anwesend ist, und nach einer Minute (in diesem Beispiel) sollte das Plugin das Licht ausschalten. Bei der Deaktivierung unternimmt das Plugin nichts und wartet 5 Minuten, bevor es wieder in den automatischen Modus wechselt und das Licht ausschaltet.</p>
