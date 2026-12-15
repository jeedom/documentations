# Änderungsprotokoll „Alarm“

>**WICHTIG**
>
>Zur Erinnerung: Wenn keine Informationen zum Update vorhanden sind, bedeutet dies, dass es sich ausschließlich um eine Aktualisierung der Dokumentation, der Übersetzung oder des Textes handelt.

# 08/12/2025

- Änderung des Tags #trigger# in #alarm_trigger#, um es mit Jeedom 4.5 kompatibel zu machen

>**WICHTIG**
>
> Achtung: Sie müssen Ihre Szenarien und die Aktionen in Ihren Alarmen aktualisieren. Diese Änderung ist auf einen Konflikt zwischen den Tags der Szenarien und den Tags des Alarms zurückzuführen, die denselben Namen hatten und sich daher gegenseitig überschrieben haben.

# 03/01/2024

- Vorbereitung auf Jeedom 4.4
- Behebung eines Problems mit der Option „Zonen trennen“ beim Wechsel des Modus
- Verbesserung der Benutzeroberfläche

# 22/01/2020

- Verbesserung der Protokolle bei mehreren Alarmen

# 21/10/2019

- Behebung eines Fehlers beim Anlegen von Geräten

# 14/10/2019

- Behebung eines Fehlers beim Umbenennen eines Modus

# 28/04/2019

- Fehlerbehebung

# 23/04/2019

- Fehlerbehebung

# 17/01/2019

- Möglichkeit, Variablen oder Berechnungen für die Haltezeit (s), die Aktivierungszeit und die Auslösezeit zu verwenden
- Aktualisierung der Dokumentation

# 18/07/2018

- Aktualisierung der Dokumentation
- Fehlerbehebung beim Umbenennen von Modi
- Ist der Alarm bereits aktiviert, wird er durch das Scharfschalten nicht erneut aktiviert
- Hinzufügen einer Option für eine Mehrzonen-Auslösung (wenn in einer anderen Zone ein Alarm ausgelöst wird, wird der Alarm aktiviert)
- Hinzufügen einer Aktion bei der Wiederaufnahme der Überwachung eines Sensors
- Hinzufügen des Tags #zone#
- Hinzufügen einer Schaltfläche zum Duplizieren eines Alarms

# 06/03/2018

- Verwaltung von verwaisten Befehlen hinzugefügt
- Wenn Sensoren deaktiviert sind, werden die entsprechenden Aktivierungsaktionen nicht mehr ausgelöst
- Fehlerbehebung
- Sensoren, die über Aktivierungsverzögerungen verfügen und nach Ablauf dieser Verzögerung weiterhin aktiv sind, lösen keinen Alarm mehr aus, sondern lösen eine KO-Aktivierung aus, wobei dieser Sensor bis zur Wiederherstellung des Normalzustands überwacht wird

# 12/02/2018

- Behebung eines Fehlers beim Verschieben von Aktionen in Auslösern

- Möglichkeit, eine Haltezeit für einen Auslöser vor der Alarmauslösung hinzuzufügen

# 01/12/2017

-   Behebung eines Fehlers beim Deaktivieren der Sensoren

-   Verwaltung der Sekunden bei der Aktivierungsverzögerung (JEED-63)

-   Rückblick auf die Nicht-Auslösung von Sofortmaßnahmen, wenn
Die Aktivierungsfrist ist leer oder null

-   Wenn bei der Aktivierung ein Sensor einen Alarm auslöst und keine Verzögerungszeit eingestellt ist
Aktivierung, dann wird der Alarm trotzdem geschaltet, wobei dieser Sensor ignoriert wird
(es sei denn, er kehrt in den Ruhezustand zurück)

-   Hinzufügen einer globalen Auslöseaktion (nicht mehr nach Zone gefiltert, es
Es wird empfohlen, diese anstelle der Aktionen von
Zonenauslösung)

-   Code-Optimierung

-   ACHTUNG: Der Alarm führt die Sofortmaßnahmen nicht mehr aus, wenn
Es gibt keine Auslöseverzögerung!!!!!! ⇒ Abgebrochen

-   Möglichkeit, die Ausführung von Aktionen in Bezug auf das
Alarmmodus

-   Befehl „Pause/Fortsetzen“ hinzugefügt

-   Verbesserung der Konfigurationsoberfläche
