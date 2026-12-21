# Enphase Envoy

Das Plugin liest die Photovoltaik-Messwerte über das lokale Netzwerk des Enphase Envoy- oder IQ Gateway-Gateways aus. Die verfügbaren Informationen hängen von den installierten Mikro-Wechselrichtern, Messklemmen und Batterien ab.

## Konfiguration

1. Geben Sie in den Plugin-Einstellungen die lokale IP-Adresse des Gateways an. Reservieren Sie diese Adresse in Ihrem Router, um zu verhindern, dass sie sich ändert.
2. Wählen Sie den Verbindungsmodus, der der **Firmware des Gateways** entspricht.
3. Speichern Sie die Konfiguration, öffnen Sie anschließend das Plugin und klicken Sie auf **Synchronisierung**. Jeedom erstellt das Gerät **Global** sowie die erkannten Einzelgeräte.

### Ab Version 7, einschließlich Version 8

Das Gateway verwendet ein JWT-Token für den lokalen Datenaustausch über HTTPS. Es stehen zwei Modi zur Verfügung.

- **Automatische Verlängerung** — Geben Sie den Enphase-Benutzernamen, das Kontopasswort und die Seriennummer des Gateways ein. Lassen Sie bei der Ersteinrichtung das Feld **JWT-Token** leer. Jeedom kontaktiert die Enphase-Server, um das Token abzurufen oder zu verlängern.
- **Manueller Token** — Auf dem [Enphase-Portal](https://entrez.enphaseenergy.com/): Melden Sie sich an und generieren Sie ein Token für das betreffende Gateway. Kopieren Sie nur das Token in das Feld **JWT-Token**. Lassen Sie die drei Enphase-Felder leer. Ersetzen Sie das Token nach Ablauf und speichern Sie anschließend die Konfiguration.

Wenn das Gateway den Zugriff verweigert (Fehler 401), versucht Jeedom zunächst, die lokale Sitzung mit dem vorhandenen Token wiederherzustellen. Wird das Token abgelehnt, sind für die automatische Erneuerung die drei Enphase-Felder sowie eine Internetverbindung erforderlich. Im Falle einer Kontoablehnung oder einer zusätzlichen Authentifizierung verwenden Sie bitte ein manuelles Token. Behandeln Sie das Token, die Cookies und die Anmeldedaten vertraulich.

### Vor Version 7

Geben Sie den lokalen Benutzernamen des Gateways ein (Standard: `envoy`) und sein lokales Passwort (standardmäßig die letzten sechs Zeichen der Seriennummer). Lassen Sie die Felder für die Versionen V7 und höher leer.

## Global Equipment

Jeedom fragt das Gateway jede Minute ab. Die Momentanleistungen werden in Watt (W) und die Energie in Wattstunden (Wh) angegeben.

| Messung | Verfügbare Steuerungsmöglichkeiten je nach Installation |
| --- | --- |
| Solarstromerzeugung | Momentanleistung, Energie des Tages, der letzten sieben Tage und seit Inbetriebnahme |
| Gesamtenergieverbrauch des Haushalts | Momentaner Stromverbrauch und Energieverbrauch in denselben Zeiträumen |
| Nettoverbrauch | Leistung und Energie unter Berücksichtigung des Austauschs mit dem Netz. Ein negativer Wert entspricht einem ins Netz eingespeisten Überschuss |
| Import und Export | Seit Mitternacht entnommene und eingespeiste Energie |
| Mikro-Wechselrichter | Anzahl der aktiven Mikro-Wechselrichter |
| Batterien | Anzahl, Zustand, Leistung und Ladezustand in % |

### Energieverbrauch heute und in den letzten sieben Tagen

Bestimmte Firmware-Versionen, insbesondere D8.3.5522 und D8.3.6022, geben möglicherweise den Gesamtwert seit der Inbetriebnahme anstelle des Tagesverbrauchs und des Verbrauchs der letzten sieben Tage an. Diese Abweichung kann auftreten, während die Leistungswerte weiterhin schwanken.

Das Plugin sorgt für konsistente Werte. Wenn es eine Anomalie feststellt, berücksichtigt es vorrangig die Differenz zwischen den Zählerständen desselben physischen Zählers. Andernfalls verwendet es die von Jeedom gespeicherten kumulierten Werte. Die Referenzwerte werden um Mitternacht in der Zeitzone von Jeedom erfasst. Die letzten sieben Tage umfassen den aktuellen Tag und die sechs vorangegangenen Tage.

Bei einer kumulierten Erzeugung von beispielsweise 15.622.358 Wh um 12 Uhr mittags und 15.620.358 Wh um Mitternacht beträgt die Tageserzeugung 2.000 Wh.

- Bewahren Sie die Verlaufsdaten zu den Befehlen **Produktion seit Beginn**, **Gesamtverbrauch seit Beginn** und **Nettoverbrauch seit Beginn** mindestens sieben Tage lang auf. Das Glätten der Archive kann die Genauigkeit der Berechnungen beeinträchtigen.
- Nach einer Erstinstallation, einem längeren Stromausfall oder einem Reset kann es vorkommen, dass ein Messwert fehlt. In diesem Fall speichert Jeedom den letzten bekannten Wert des betreffenden Befehls. Überprüfen Sie das Erfassungsdatum. Der nächste tägliche Messwert wird gegen Mitternacht erfasst. Es kann bis zu sieben Tage dauern, bis alle Messwerte vorliegen.
- Wenn die vom Netz getrennten Zähler mit ihren Referenzwerten verfügbar sind, kann das Plugin die täglichen Ein- und Ausspeisungen direkt messen. Andernfalls schätzt es diese anhand der Nettoleistung. Eine Unterbrechung der Datenerfassung von mehr als fünf Minuten wird bei dieser Schätzung nicht berücksichtigt.

**Nach dem Update** behalten die bestehenden Befehle ihre Identifikatoren bei. Szenarien, virtuelle Geräte und Dashboards bleiben mit denselben Befehlen verknüpft. Frühere fehlerhafte Werte, die bereits in Jeedom oder einem anderen Plugin gespeichert wurden, werden nicht geändert.

## Einzelgeräte

Die Leistung und die Spitzenleistung der Mikro-Wechselrichter werden minütlich aktualisiert. Das Inventar wird alle 30 Minuten auf den Status der Erzeugung, der Kommunikation und der Bereitstellung abgefragt. Bei kompatiblen Batterien werden zudem der Ladezustand und die maximale Zelltemperatur in °C angegeben.

## Diagnose

- **Keine Maßnahmen** — Überprüfen Sie die IP-Adresse, den lokalen Zugriff über Jeedom und die Verbindungsart. Starten Sie eine Synchronisierung, falls die Geräte noch nicht angelegt wurden.
- **Es werden nur die Erzeugungsdaten übertragen** — Überprüfen Sie, ob die Verbrauchsmessklemmen am Gateway vorhanden und aktiviert sind. Ohne diese Maßnahmen kann der Verbrauch der Wohnung nicht berechnet werden.
- **Die Energieverbrauchsdaten scheinen inkonsistent zu sein** — Vergleichen Sie die kumulierten Werte und deren Verlauf um Mitternacht. Überprüfen Sie die Zeitzone von Jeedom und das Datum der Befehlserfassung. Geben Sie bei einer Meldung die Firmware, das Modell, die Art der Messung (Gesamt- oder Nettoverbrauch) und gegebenenfalls das Vorhandensein von Batterien an. Blenden Sie Seriennummern und Anmeldeinformationen in den Protokollauszügen aus.
