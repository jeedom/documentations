# Automatisches Senden von Statusmeldungen an Alexa

Die Option **Statusänderungen an Alexa senden** in den Einstellungen des
Plugin, mit dem Alexa aktualisiert werden kann, wenn ein Jeedom-Informationsbefehl
Wechselt, ohne auf eine Anfrage von Alexa zu warten. Diese Funktion ist standardmäßig deaktiviert.

## Aktivierung

1. Einrichtung der Cloud-Service-Version, die mit Alexa Events und den
Amazon-Berechtigungen. Das Entwicklerverfahren ist beschrieben in
`jeedom/cloud-service`, Datei `docs/alexa-events.md`.
2. Installieren Sie diese ASH-Version und überprüfen Sie die generischen Typen und Befehle
Informationen zu den übertragenen Geräten.
3. Aktivieren Sie das Kontrollkästchen **Statusänderungen an Alexa senden** und speichern Sie anschließend.
4. Die Erkennung der Geräte in Alexa erneut starten, um deren Daten zu aktualisieren
Funktionen. Bestehende Anmeldedaten bleiben erhalten.

Die einzigen Alexa-Eigenschaften, die über Informationsbefehle abgerufen werden können, sind
als proaktiv deklariert. Szenen und Aktionen ohne Statusrückmeldung
erzeugen keine falschen Zustände. Starten Sie die Erkennung nach der Aktivierung erneut, um
dass Alexa diese proaktiven Funktionen kennt.

## Funktionsweise

Ein schlanker Listener erfasst den Wert und das Datum des Ereignisses in einer lokalen Warteschlange
auf Festplatte. Die HTTP-Übertragung erfolgt in einem Hintergrundprozess. Die Übergänge
Schnelle Vorgänge, zum Beispiel „öffnen“ und dann „schließen“, werden in ihrer Reihenfolge beibehalten; eine
Ein wiederholter identischer Wert löst keine erneute Übertragung aus. Die Umrechnungen und
UTC-Zeitstempel werden zusammen mit den Antworten auf Alexa-Anfragen weitergegeben.

Aktionsbefehle werden niemals ausgeführt, um einen Status abzurufen. Eine Änderung
während der Bearbeitung eines Alexa-Auftrags erfasst und markiert `VOICE_INTERACTION`.
Für andere Ereignisse, für die Jeedom keine zuverlässige gemeinsame Quelle angibt,
Die verwendete Ursache ist `PHYSICAL_INTERACTION`. Der Ursprung einer asynchronen Rückmeldung
Eine verspätete Reaktion kann daher nicht immer mit dem ursprünglichen Sprachbefehl in Verbindung gebracht werden.

Verfügbarkeit `Alexa.EndpointHealth` ist den Berichten beigefügt und kann in den
Antworten auf Alexas Fragen. Der Jeedom-Status `timeout` dient dazu, ein
Nicht zugängliche Ausrüstung. Diese Eigenschaft meldet keine proaktiven Ereignisse
Autonomie: Jeedom liefert nicht für jedes Ereignis eine sofortige und zuverlässige Rückmeldung
Änderung der Verfügbarkeit.

Wenn der Versand an die Cloud fehlschlägt, wird das Ereignis gespeichert und der minutentaktige Cron-Job startet den Versand erneut.
Die Cloud sendet die Änderung direkt an Amazon und bestätigt den Versand nach deren
Antwort. Ein vorübergehender Fehler bei Amazon wird daher vom Plugin ebenfalls erneut versucht.
Es gibt nur eine Warteschlange auf der Jeedom-Seite, die auf 5.000 Ereignisse begrenzt ist; weitere Ereignisse
24-Stunden-Daten werden verworfen. Sie enthält Statusangaben, keine Amazon-Token. Die Cloud
speichert die Tokens in seiner bestehenden OAuth-Tabelle und verwaltet deren Erneuerung.

Das Routing berücksichtigt die Installation, das Market-Konto, Multi-Box-Konten und die
Gerätegruppen, basierend auf den vorhandenen Callbacks und dem ASH-API-Schlüssel
aktuell. Ausstehende Ereignisse verwenden nach der Schlüsselrotation den neuen Schlüssel.

## Diagnose

- **Kein Status aktualisiert**: Option, Jeedom-Statusrückmeldung und Empfang überprüfen
Berechtigungen `AcceptGrant` auf Serverseite, anschließend eine neue Alexa-Erkennung durchführen.
- **Verzögerte Übertragung** im ASH-Protokoll: Der Server hat den Empfang nicht bestätigt
wird bearbeitet. Die Warteschlange bleibt erhalten und der Versand wird erneut versucht.
- Eine Netzwerkverzögerung, ein Ausfall der Cloud oder von Amazon kann zu Verzögerungen bei den Updates führen.
Die gewohnte Funktionsweise von Befehlen und Abfragen bleibt weiterhin verfügbar.

Durch Deaktivieren der Option werden die Listener entfernt und die lokalen Zustände gelöscht, indem
Warten. Um auch die bereits bei Alexa angekündigten Funktionen zu deaktivieren, wiederholen Sie
Eine Entdeckung nach der Sicherung.

Lokale Validierung: `php tests/report-state.php`, ohne Jeedom-Installation und ohne
Zugang zu Amazon. Ein Test mit einem Skill und einem Amazon-Entwicklerkonto ist weiterhin möglich
vor der Veröffentlichung erforderlich.
