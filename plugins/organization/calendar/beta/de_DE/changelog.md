# Änderungsprotokoll Agenda

>**WICHTIG**
>
>Wenn keine Informationen zum Update vorhanden sind, bedeutet dies, dass es sich ausschließlich um eine Aktualisierung der Dokumentation, der Übersetzung oder des Textes handelt.

# 18/12/2026

- Die Datumsangaben auf der Registerkarte „Planung“, die beim Bearbeiten eines Ereignisses auf einem Smartphone oder Tablet leer angezeigt wurden (TT/MM/JJJJ --:--), wurden korrigiert.
- Das Debug-Protokoll enthält detaillierte Angaben zu den Start- und Endaktionen jedes Ereignisses sowie zu deren Übertragung an den Core.
- Fehler, die während der Verarbeitung eines Ereignisses abgefangen werden, werden im Agenda-Protokoll angezeigt.

# 11/12/2026

- Leistungsverbesserung: Die Berechnung der Vorkommen wird auf den angeforderten Bereich beschränkt
- Anpassung der Feiertage über das folgende Jahr hinaus
- Behebung von PHP-8-Warnungen
- Behebung einer möglichen Zeitverschiebung von einer Stunde bei den stündlichen Wiederholungen nach der Umstellung auf die Sommerzeit

# 12/08/2026

- Behebung von zwei schwerwiegenden Fehlern, die beim Wiederherstellen eines Backups auftreten können
- Neue Methode zur Übersetzung der Dokumentation und des Changelogs

# 09/06/2026

- Aktualisierung der Bibliothek `fullcalendar` von 6.1.9 auf 6.1.20

# 08/06/2026

- Ersetzung von jQuery durch natives JavaScript in den Desktop-Ansichten
- Sperren und Bestätigen des Schließens des Bearbeitungsfensters eines Ereignisses, das gerade bearbeitet wird
- Behebung mehrerer Anzeigefehler in der Ereignisliste
- Unterstützung von Übersetzungen im Widget
- Erforderliche Mindestversion des Jeedom-Cores: 4.4.12

# 26/08/2024

- Ein Fehler bei der stündlichen Wiederholung eines Ereignisses wurde behoben
- Unterstützung benutzerdefinierter Gerätebilder (Jeedom 4.5)

# 23/01/2024

- Ein Fehler beim Löschen eines Vorkommens eines wiederkehrenden Ereignisses wurde behoben

# 08/01/2024

- Vorbereitung auf Jeedom 4.4
- Benutzer mit eingeschränkten Rechten können jetzt Änderungen über das Widget vornehmen

# 01/12/2023

- Optimierung der Berechnung der Vorkommen **Nach Datum einbeziehen/ausschließen**

# 27/11/2023

- Aktualisierung der Bibliothek `fullcalendar` von 6.0.1 auf 6.1.9
- Hinzufügen einer Ansicht **Jahr**
- Die ausgewählte Ansicht wird beim Speichern des Equipments gespeichert

# 17/03/2023

- Bereitstellung einer API zum Auflisten, Hinzufügen, Bearbeiten und Löschen eines Ereignisses.

# 22/12/2022

- Aktualisierung der Bibliothek `fullcalendar` von 3.10.5 auf 6.0.1
- Hinzufügen einer Ansicht **Planung**, in der alle Ereignisse der Woche aufgelistet sind
- Erforderliche Mindestversion des Jeedom-Cores: 4.2

# 25/01/2022

- Es wurde ein Fehler behoben, der wiederholte Ereignisse mit einem Start- oder Enddatum zwischen 2 und 3 Uhr morgens verschieben konnte
- V4.2-Optimierungen

# 02/12/2021

- Fehlerbehebungen
- Vorbereitung für Jeedom 4.2
- Wechseln Sie zur stabilen Version

# 08/11/2021

- Möglichkeit, Daten gemäß allen Ereignissen eines Tagebuchs ein- / auszuschließen

# 21/10/2021

- Ergänzung des Gerätelayouts im Tischmodus

# 11/12/2020

- Aktualisierung der Kalender-Anzeigebibliothek *(behebt einen Anzeigefehler im Wochenmodus)*

# 07/12/2020

- Ein Fehler in der Farbe der Ereignisse in der Agenda in V4 wurde behoben

# 29/10/2020

- Fehler bei jährlichen Wiederholungen und 32-Bit-Betriebssystem behoben

# 20/03/2020

- Fehlerbehebung in Spanisch

# 15/11/2019

- Fehlerbehebungen

# 23/10/2019

- Widget-Verbesserung

# 14/10/2019

- Verbesserte Oberfläche

# 03/06/2019

- Fehlerbehebungen

# 13/05/2019

- Fehlerbehebungen

# 09/05/2019

- Fehlerbehebungen

# 28/04/2019

- Fehlerbehebungen

# 08/04/2019

- Fehlerbehebungen
- Verbesserte Oberfläche

# 18/03/2019

- Beim Löschen eines Ereignisses werden die Endaktionen nicht mehr ausgeführt
- Verbesserte Oberfläche
- Fehlerbehebungen

# 08/01/2018

- Es wurde ein Fehler beim Ein-/Ausschließen von Daten behoben, wenn diese ausgeschlossen/eingeschlossen waren

# 14/10/2018

- Fehlerkorrektur bei nicht wiederholten Ereignissen

# 12/10/2018

- Hinzufügen einer Neuprogrammierung aller Ereignisse jeden Tag um 00:00 Uhr

# 16/10/2018

- Kleinere Schnittstellenkorrektur
- Hinzufügung der Bestellung zum Einschluss / Ausschluss des Datums aus den Szenarien

# 15/10/2018

- Korrektur eines Fehlers bei Aufnahme des Datums

# 29/03/2018

- Korrektur eines Fehlers bei "bis", wenn die Wiederholung keine einfache Wiederholung ist

# 26/03/2018

- Behebung eines Fehlers auf den Bildern der Konfigurationsseite
- Behebung eines Fehlers bei der Berechnung der Wiederholungshäufigkeit von Ereignissen, wenn kein Grenzwert definiert ist.

# 02/03/2018

- Wenn beim Reaktivieren der Agenda eine Veranstaltung im Gange ist, werden die Startaktionen gestartet

# 27/02/2018

- Entfernung der Befehle zum Aktivieren/Deaktivieren *(um einen Zeitplan aus einem Szenario heraus zu deaktivieren, muss nun die Funktion zum Deaktivieren von Geräten verwendet werden)*
