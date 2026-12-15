# Plugin „Anwesenheitssimulation“

Mit diesem Plugin lässt sich auf einfache Weise glaubwürdig vortäuschen, dass jemand zu Hause ist, wenn man eigentlich nicht da ist (zufällige Uhrzeiten und Dauer der Ereignisse).

Hier finden Sie [hier](https://blog.jeedom.com/4266-simulation-de-presence/) Ein Artikel, der ein Beispiel für die Konfiguration des Plugins zeigt

# Einrichtung der Plugins

Hier gibt es nichts Besonderes – einfach das Plugin installieren und aktivieren

# Konfiguration der Simulationen

Auf der ersten Registerkarte finden Sie alle Einstellungen für Ihre Geräte:

- Gerätename: Name Ihres Simulationsgeräts,
- Übergeordnetes Objekt: Gibt das übergeordnete Objekt an, zu dem das Gerät gehört,
- Aktivieren: Damit können Sie Ihre Geräte aktivieren,
- Sichtbar: Macht Ihre Geräte auf dem Dashboard sichtbar.

Anschließend müssen Sie noch zwei weitere Einstellungen vornehmen:

- Breiten- und Längengrad Ihres Wohnorts, damit das Plugin die Sonnenauf- und -untergangszeiten lokal berechnen kann

Auf der zweiten Registerkarte finden Sie die Einstellungen für die Simulationen:

- Sie haben einen Namen (damit man sie leichter wiederfindet)
- Eine Startbedingung: Ist die Bedingung falsch, wird die Simulation nicht ausgeführt (wenn Sie nichts eingeben, wird die Konfiguration zwangsläufig gestartet). Diese Bedingung wird zum Zeitpunkt des Simulationsstarts ausgewertet (und nicht zum Zeitpunkt der Programmierung).
- Eingabeaktionen: werden beim Start der Simulation ausgeführt
- Ausgangsaktionen (optional): werden am Ende der Simulation ausgeführt
- Startzeiten und Laufzeiten:
  - Die Startzeit kann zwischen zwei Grenzwerten festgelegt werden (beispielsweise zwischen 18:30 und 19:30 Uhr; das Plugin wählt dann jeden Tag eine zufällige Uhrzeit zwischen diesen beiden Grenzwerten aus).
  - Die Startzeit kann sich nach dem Sonnenaufgang richten (zum Beispiel von -20 für 20 Minuten davor bis 30 für 30 Minuten danach oder 6:00 und 30 Min., damit etwas zwischen 6:00 Uhr und 30 Minuten nach Sonnenaufgang beginnt)
  - Die Startzeit kann sich nach dem Sonnenuntergang richten (z. B. von -10, d. h. 10 Minuten davor, bis 15, d. h. 15 Minuten danach)
- eine Dauer oder eine Endzeit
  - Wenn es sich um eine Dauer handelt, geben Sie einfach 20 als Mindestwert und 40 als Höchstwert ein, um eine zufällige Dauer zwischen 20 und 40 Minuten zu erhalten.
  - Für eine feste Endzeit zwischen 19:05 und 19:35 Uhr muss man 19:05 als Mindestwert und 19:35 als Höchstwert eingeben.
- Wiederholung: Ermöglicht es, die Start-/End-Aktion X-mal über den Zeitraum hinweg zu wiederholen (Achtung: Der Zeitraum muss länger als 2 Minuten sein; Sie können beispielsweise bei einer Simulation mit einer Dauer von 5 Minuten keine 5 Wiederholungen festlegen). Wichtig: Es wird empfohlen, nicht mehr als 5 Wiederholungen festzulegen, da das System darüber hinausgehende Wiederholungen möglicherweise nicht ausführt.

>**HINWEIS**
>
> Das Format für die Uhrzeit lautet hh:mm. Für 12:30 Uhr muss man also 12:30 eingeben.

>**HINWEIS**
>
> Alle Felder müssen vollständig ausgefüllt werden, da das Plugin sonst Ihre Simulation nicht berechnen kann und unkorrekte Ergebnisse liefert.

>**WICHTIG**
>
> Das Plugin zeigt Ihnen die voraussichtlichen Zeiten der Simulation für den nächsten Zeitraum an (wenn Sie mehrere Zeiträume haben, sehen Sie daher nur den nächsten).

>**WICHTIG**
>
> Das Plugin arbeitet mit 24-Stunden-Zyklen von 00:00 Uhr bis 23:59 Uhr; eine Programmierung kann nicht innerhalb des laufenden Zyklus erfolgen. Zusammenfassend lässt sich also sagen, dass jede Programmierung erst am nächsten Tag beginnt.
