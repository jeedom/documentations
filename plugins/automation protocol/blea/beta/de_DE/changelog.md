# Änderungsprotokoll Bluetooth-Advertisement

>**WICHTIG**
>
>Zur Erinnerung: Wenn keine Informationen zum Update vorhanden sind, bedeutet dies, dass es sich ausschließlich um eine Aktualisierung der Dokumentation, der Übersetzung oder des Textes handelt.

# 14/12/2026

- Neues Modell: Xiaomi LYWSD03MMC mit alternativer Firmware atc1441 oder pvvx (Messwerte im Advertising-Modus empfangen, ohne Bindkey)
- Neues Modell: Triones RGB-LED-Streifen
- Neues Modell: BeeWi BBW200 Temperatur-/Feuchtigkeitssensor (Otio)
- Neues Modell: Rollladen Schneider Wiser Odace

# 11/12/2026

- Korrektur der Schaltfläche **Befehl hinzufügen** auf der Registerkarte „Befehle“
- Korrektur des Akkustands der Batterie des Xiaomi LYWSD02

# 23/05/2025

- Behebung des Speicherlecks unter Debian 11
- Deaktivierung des automatischen Neustarts des Daemons in der Nacht

# 22/09/2024

- Behebung eines Problems beim nächtlichen Neustart des Daemons, der nicht immer korrekt neu gestartet wurde

# 02/09/2024

- Einführung eines nächtlichen Neustarts des Daemons (um Speicherprobleme zu vermeiden)

# 29/06/2024

- Behebung eines Fehlers in der Ajax-Ausnahmefunktion.

# 06/04/2021

- Entfernung der Überprüfung der Bluepy-Version ;

# 20/11/2020

- Allgemeine Optimierungen
- Neue Darstellung der Liste der Objekte
- Hinzufügen des Tags „V4-Kompatibilität“

# 30/08/2019

- Hinzufügen einer Ausnahmebehandlung

# 22/08/2019

- Hinzufügen des Divoom Tivoo
- Kleinere Verbesserungen

# 19/08/2019

- Hinweis: Denken Sie daran, die API-Stufe in Jeedom anzupassen, wenn Sie Antennen verwenden
- Hinzufügen bestimmter DIVOOM-Geräte (Achtung: Hierfür ist ein Neustart der Abhängigkeiten erforderlich). Ich füge dies nicht in die Abhängigkeitsprüfung ein, da es sich lediglich um spezifische Abhängigkeiten für diese Geräte handelt; es ist daher nicht notwendig, alle Nutzer zu zwingen, die Abhängigkeiten neu zu starten.
- Anzeige des Zustands der Batterie bei den Cleargrass-Modellen
- Kleinere Verbesserungen

# 30/07/2019

- Behebung eines Fehlers im Dotti im Zusammenhang mit der Umstellung auf Python 3

# 29/07/2019

- Kleinere Fehlerbehebungen
- Trennung unbekannter Geräte auf der Geräteseite
- Möglichkeit, alle unbekannten Geräte mit einem Klick zu löschen (nur diejenigen, die keinem Objekt zugeordnet sind)
- Behebung eines Fehlers beim selektiven Scan „Unbekannt“
- Allgemeine Verbesserungen

# 20/07/2019

- Änderung der Methode für die gesamte Playbulb-Produktreihe (eine einzige Konfiguration und Grafiken) – keine Abhängigkeiten mehr von den verschiedenen Versionen (jetzt werden beim Einbinden die Adressen der verschiedenen Methoden abgerufen)
- Hinzufügung der V2-Skala mit Gewicht und Impedanz (sowie einer ganzen Reihe berechneter Messwerte). Benutzerverwaltung für die Berechnungen (über die Schaltfläche „Erweiterte Einstellungen“)
- Änderung der Miscale V1 (die Benutzer müssen neu angelegt werden), aber man erhält einige zusätzliche Informationen
- Für die Playbulbs empfehle ich, alle Geräte erneut einzubinden.
- Behebung eines Fehlers im Netzwerkdiagramm im Offline-Modus
- Behebung eines Fehlers bei der Regenerierung von Befehlen auf Anfrage
- Beim Einbinden werden die Sende- und Empfangsantennen automatisch mit der Antenne belegt, über die das Einbinden erfolgte
- Änderung des Präsenzkonzepts (keine ständige Wiederholung mehr erforderlich, kein „return state“ und keine „return state time“ mehr erforderlich); nun gibt es einen Präsenzbefehl pro Antenne und Raum sowie einen Präsenzbefehl, der von den anderen abhängt
- Es ist nun möglich, das Scan-Intervall und die Anzahl der Scans einzustellen, bei denen ein Gerät nicht sichtbar ist, um es als abwesend zu melden (verbesserte Erkennung von An- und vor allem Abwesenheit)
- Möglichkeit, alle Antennen mit einem Klick zu aktualisieren
- Möglichkeit, alle Antennen mit einem Klick neu zu starten
- Bei einem Update des Plugins werden die Antennen aktualisiert und neu gestartet (kann manchmal fehlschlagen)
- Wechsel in den passiven Scan-Modus, außer beim Einlernen (mit Speicherung der Jeedom-Konfiguration, um zu erkennen, welches Gerät welches ist)
- Umstellung auf Python 3
- Benutzerdefinierte Anpassung von bluepy mit verbesserter Fehlerbehandlung (möglicherweise keine Abstürze mehr bei Proxmow und VMware)
- Einführung eines Verbindungszeitlimits direkt in Bluepy, um zu verhindern, dass ein Verbindungsversuch endlos wiederholt wird
- Wenn der Local-Daemon den Status „NOK“ hat, werden die lokalen Anwesenheiten auf 0 gesetzt
- Wenn eine Antenne länger als eine Minute nicht kommuniziert hat, werden die Anwesenheitswerte dieser Antenne auf 0 gesetzt
- Es wurde die Möglichkeit hinzugefügt, neue Konfigurationen abzurufen, ohne das Plugin zu aktualisieren
- Hinzufügen eines passiven oder aktiven Modus für den Scan
- Neugestaltung der Seite „Ausstattung“
- Hinzufügen einer Option zur Anzahl der Scans, um gerätespezifische Ausnahmen zu berücksichtigen (falls definiert, ersetzt dies die globale Einstellung für dieses Gerät)
- Es wurde die Möglichkeit hinzugefügt, alle Geräte an einer Antenne oder in einem Raum mit einem Klick zu definieren
- Möglichkeit, genau auszuwählen, welche Produkttypen bei einem Scan berücksichtigt werden sollen (mit der Option, alle auszuwählen)

# 26/06/2019

- Hinzufügen des Xiaomi Cleargrass
- Hinzufügen des Xiaomi lywsd02
- Start der dynamischen Modellverwaltung
- Beginn der Überarbeitung der Playbulb-Produktreihe, um Unterschiede aufgrund der Firmware zu beseitigen
- Behebung eines Fehlers beim Daemon-Status in bestimmten Fällen
- Freigabe der Funktionen „Refresh“ und „Verzögerung“: Jeder Nutzer kann tun, was er will (aber bitte Vorsicht)
- Hinweis: Bei den Xiaomi HT- und Miflora-Geräten ist kein Refresh mehr erforderlich: Das schont die Batterie, verbessert die Reichweite und spart Datenvolumen. Ich empfehle, den erzwungenen Refresh nicht zu aktivieren, da er nicht mehr notwendig ist – es sei denn, Ihr Gerät scheint nicht richtig zu kommunizieren.

# 22/05/2019

- Umstellung der Geräteseite auf V4-Kompatibilität.
- Verbesserung des Xiaomi-Hygrothermographen (keine Verbindung mehr für die Daten erforderlich) – danke @kipk
- Verbesserung von Miflora (keine Datenverbindung mehr erforderlich)

# 09/03/2019

- Einführung der automatischen Verwaltung des Daemons auf den Antennen.
- Regelung bei Minustemperaturen
- Korrektur bei der Aktualisierung der NUTs (Informationen zur Batterie)

# 16/01/2019

- Behebung eines Problems bezüglich des maximal möglichen Werts eines Befehls

# 07/06/2018

- Verbesserung des Skripts für Abhängigkeiten.
- Die Abhängigkeitsprüfung wurde entfernt; sie bleibt vorerst jedoch auf jeden Fall grün (denken Sie daran, die Abhängigkeiten während der Installation auszuführen)

# 06/04/2018

- Wahrscheinliche Behebung eines Fehlers bei der Aktualisierungsbenachrichtigung für Hygrothermograph und Miflora (erfordert bei den betroffenen Nutzern wahrscheinlich einen Neustart der Abhängigkeiten)

# 28/03/2018

- Ergänzung zur DreamScreen-Konfiguration
- Änderung des Daemons zur Präzisierung der Protokolle
- Änderung der Erkennung von MI_SCALE V1
- Watchdog bluepy-helper (im Test)

# 10/02/2018

- Behebung eines Fehlers im Netzwerkdiagramm-Modal, falls ein Gerät kein Objekt hatte

# 01/03/2018

- Konfigurationsdatei für das Xiaomi-Thermometer/Hygrometer mit Display hinzugefügt
- Hinzufügen einiger Awox-Mesh-Konfigurationen
