# Änderungsprotokoll JeeZigbee

>**WICHTIG**
>
>Wenn keine Informationen zum Update vorhanden sind, bedeutet dies, dass es sich ausschließlich um eine Aktualisierung der Dokumentation, der Übersetzung oder des Textes handelt.

- Konfiguration: Der Typ **Ember** wird nun für alle Controller mit einer EmberZNet-Firmware der Version 7.4 oder höher angezeigt, und eine Meldung erklärt, wann Ember dem EZSP-Treiber (von Zigbee2MQTT als veraltet eingestuft) vorzuziehen ist. EZSP bleibt der Standardtyp für die Boxen ([#84](https://github.com/jeedom/plugin-z2m/issues/84))
- Dokumentation: Hinzufügen eines Abschnitts „EZSP oder Ember“ mit der Anleitung zum Umstieg auf Ember
- Der Befehl **Aktualisieren** fragt bei Zigbee2MQTT keine Werte mehr ab, die nicht auf Abruf gelesen werden können (vermeidet Fehler wie „No converter available“).
- Korrektur von **Einbindung beenden**, wodurch das Zigbee-Netzwerk 180 Sekunden lang wieder geöffnet wurde, anstatt es zu schließen (Zigbee2MQTT 2.x)
- Behebung eines Problems mit der Schaltfläche zum Aktualisieren der Firmware, die im Ember-Modus nicht sichtbar war
- Hinzufügen einer Option zur Korrektur des Bootloaders, falls das Firmware-Update auf Luna fehlgeschlagen ist

# 11/04/2026

- Es gibt keine Änderungen am Plugin; dieses Update dient lediglich dazu, ein neues Übersetzungs- und Dokumentationsmanagementsystem zu testen.
- Fehlerbehebung

# 09/04/2026

- Änderung der Überprüfung des Daemon-Status zur Vermeidung von Fehlalarmen

# 17/03/2026

- Behebung eines Fehlers bei „Luna“ oder dem Plugin, der eine Rückkehr zur Version 1.42.0 von „zigbee2mqtt“ erzwang

# 16/03/2026

- Automatische Konfiguration des Plugins auf den offiziellen Boxen *(Jeedom 4.5.3 mini)*

# 11/03/2026

- Behebung eines Fehlers beim Empfang eines leeren action_code, durch den der Befehl nicht aktualisiert wurde

# 29/12/2025

- Tippfehler
- Hinzufügen der Option NODE_OPTIONS=--max_old_space_size=1536 beim Start von zigbee2mqtt
- Verbesserung des Installationsprozesses

# 25/11/2025

- Verbesserung der Firmware-Aktualisierung
- Korrektur eines Übersetzungsfehlers

# 18/11/2025

- Rückmeldung zum Zigbee-Firmware-Update für die Luna

>**WICHTIG**
>
>Es ist nun möglich, Zigbee2MQTT 2.X (derzeit 2.6.0) auf einem Luna zu installieren, allerdings muss zuvor die Firmware aktualisiert werden (über die Plugin-Konfiguration und dann über die Schaltfläche „Firmware aktualisieren“) und anschließend muss von EZSP auf Ember umgestellt werden (ebenfalls über die Plugin-Konfiguration von Jezigbee). Bei Problemen wenden Sie sich bitte an den Support.

# 22/10/2025

- Behebung eines Problems bei der Firmware-Aktualisierung für bestimmte Luna-Geräte

# 17/09/2025

- Behebung eines Problems beim Aktualisieren der Firmware der Luna

# 16/09/2025

- Bessere Rechteverwaltung beim Start des Daemons
- Neue Firmware (8.0.3.0) für die Luna hinzugefügt

>**WICHTIG**
>
>Es ist nun möglich, Zigbee2MQTT 2.X (derzeit 2.6.0) auf einem Luna zu installieren, allerdings muss zuvor die Firmware aktualisiert werden (über die Plugin-Konfiguration und dann über die Schaltfläche „Firmware aktualisieren“) und anschließend muss von EZSP auf Ember umgestellt werden (ebenfalls über die Konfiguration des Jezigbee-Plugins).

# 24/06/2025

- Standardversion von zigbee2mqtt: 2.4 (außer bei den Luna-Geräten)
- Behebung eines Darstellungsfehlers beim Einbinden in z2m 2.3 oder höher

# 14/01/2025

- Aktualisierung der Dokumentation

# 07/01/2025

- Die Standardversion von zigbee2mqtt ist nun 1.42.0
- Unterstützung für die Installation der Version 2.0.X von zigbee2mqtt (Achtung: Derzeit ist die Installation zwar möglich, es kann jedoch nicht garantiert werden, dass alles funktioniert, auch wenn die ersten Tests vielversprechend sind)
- Fehlerbehebung

# 16/12/2024

- Aktualisierung der Dokumentation
- Die Schaltfläche zum Aktualisieren der Firmware ist ausgeblendet, wenn Sie sich im Fernzugriffsmodus befinden
- Verbesserung des Startvorgangs des Daemons
- Standardmäßig befindet sich das Plugin im lokalen Modus (anstatt auf die Konfiguration zu warten).
- Die Standardversion von zigbee2mqtt ist 1.41 (vorübergehend, bis zur Veröffentlichung von Version 2.0)
- Deaktivierung der Schaltfläche zum Aktualisieren der Firmware auf den Luna-Geräten (vorübergehend)

# 27/09/2024

- Änderung der Mindestversionen: Core 4.4 und Debian 11 als Mindestanforderung

# 24/09/2024

- Hinzufügen eines Links auf der Geräteseite, der zur Zigbee2MQTT-Seite des Geräts weiterleitet, um weitere Informationen zu erhalten

# 10/09/2024

- Bei Boxen mit Elelabs-Dongles besteht die Möglichkeit, die Ember-Firmware zu flashen (dies ist experimentell; es kann dazu führen, dass Ihr Dongle komplett ausfällt, und wird weder durch die Garantie noch durch den Support abgedeckt).
- Behebung eines Fehlers, wenn das Stamm-Topic nicht „zigbee2mqtt“ lautet

# 05/08/2024

- Verbesserung der Bildverwaltung
- Korrektur der Baudrate bei Deconz
- Behebung eines Fehlers bei der Anzeige des Konfigurationsfensters eines Knotens, wenn ein Gerät gelöscht wird, während es in einem anderen als Binding verwendet wird

# 16/07/2024

- Behebung eines Fehlers, der ein Update von zigbee2mqtt anzeigte, obwohl die Version bereits auf dem neuesten Stand war
- Hinzufügen des Schlüsseltyps „Ember“
- Behebung eines Problems beim ersten Start des Daemons hinsichtlich der Berechtigungen für die Protokolldatei
- Behebung eines Problems bei einigen Bildern

# 22/04/2024

- Behebung eines Fehlers beim Duplizieren von Befehlen (in Szenen)
- Behebung eines Fehlers bei Schiebereglern mit negativen Werten

# 03/04/2024

- Behebung eines Fehlers im Image der neuesten Version von zigbee2mqtt

# 20/03/2024

- Behebung eines Fehlers beim Befehl „refresh“

# 13/03/2024

- Einschränkung des Zigbee-Firmware-Updates auf Luna bei Luna-Boxen (verhindert eine Beschädigung des Zigbee-Chips bei falscher Auswahl)

# 26/02/2024

- Behebung eines Problems bei der Installation von MQTT
- Änderung am Unterthema (es handelt sich nun um ein befehlsspezifisches Konfigurationsfeld). Bitte achten Sie darauf, Ihre Befehle entsprechend zu aktualisieren, falls Sie diese verwendet haben.
- Änderung der Syntax des Felds „logicalId“ für Aktionen (Umstellung auf den JSON-Modus). Die neue Syntax finden Sie in der Dokumentation des Plugins.
- Hinzufügen des Ports /dev/ttyAMA0 für raspbee2 auf dem RPi
- Fehlerbehebung
- Hinzufügen einer Schaltfläche zum Deaktivieren des Einbindungsmodus
- Verbesserung der Erkennung des Einschaltmodus
- Fehlerbehebung (das Plugin ignoriert nun leere Werte für Befehle)

# 19/02/2024

- Behebung eines Problems bei der Installation von MQTT


# 17/01/2024

- Verbesserung der Firmware-Aktualisierung auf Luna
- Bessere Portverwaltung auf Luna
- Vereinfachung der Portliste
- Möglichkeit, eine Nachricht an ein Unterthema des Befehls „set“ zu senden: arm_mode/mode::arming_stay
- Fehlerbehebung
- Verwaltung der Statusrückmeldung für Gruppen

# 26/12/2023

- Verbesserung des Beendigungsvorgangs des Zigbee2MQTT-Daemons
- Fehlerbehebung

# 21/12/2023

- Streichung des Begriffs „Instanz“
- Möglichkeit, eine Einbindung direkt auf einem Router-Modul zu starten
- Unterstützung für die Conbee 3 hinzugefügt
- Unterstützung für den Raspberry Pi 2 hinzugefügt

# 08/12/2023

- Hinzufügen einer Option „Meldungen nicht zulassen, wenn das Gerät seit mehr als (s) nicht gesehen wurde“ (Nur für fortgeschrittene Benutzer)

# 05/12/2023

- Unterstützung für das Zigbee-Firmware-Update auf Luna (Beta)
- Unterstützung von langen logicalId-Werten in Befehlen
- Möglichkeit, einen Befehl „refresh“ zu erstellen (man muss einen Befehl hinzufügen, dann „Aktion/Standard“ auswählen und im Feld „Logical ID“ „refresh“ eingeben)
- Möglichkeit, einen Cron-Job hinzuzufügen, der die Aktualisierung der Werte anfordert (Achtung: Es gibt keine Garantie dafür, dass das Modul die Werte tatsächlich aktualisiert – es muss diese Funktion unterstützen)
- Behebung eines Fehlers in der neuesten Version von Zigbee2MQTT


# 06/11/2023

- Behebung eines Fehlers bei der Gruppenverwaltung
- Code-Optimierung
- Behebung von Fehlern bei der Installation des Plugins (Fehler 500)

# 22/09/2023

- Möglichkeit, die Version von Zigbee2MQTT auszuwählen

>**WICHTIG**
>
>Für diejenigen, bei denen nach den letzten Updates Probleme mit nicht erreichbaren Modulen auftreten, gilt es, ein Jeedom-Backup von vor dem Update wiederherzustellen und das Update anschließend erneut durchzuführen. Ich entschuldige mich aufrichtig für diesen Fehler, der bei einigen von Ihnen auftritt. Er ist auf eine unerwartete Funktion von Zigbee2MQTT zurückzuführen, die ich in meinen verschiedenen Testumgebungen nicht habe.

# 20/09/2023

- Behebung eines Fehlers in der Version von Zigbee2MQTT

# 19/09/2023

- Behebung eines Fehlers bei der Aktualisierung der Abhängigkeiten (Zigbee2MQTT), falls Sie eine Wiederherstellung von Jeedom durchgeführt haben

# 08/09/2023

- Behebung eines Fehlers, der die korrekte Erstellung von Befehlen verhinderte

# 04/09/2023

- Möglichkeit, den Listening-Port von Zigbee2MQTT zu konfigurieren
- Behebung eines Problems bei Befehlen vom Typ „Farbe“
- Korrektur bei der Auftragserstellung, die in bestimmten Fällen möglicherweise nicht funktionierte
- Verbesserung der Befehlsbenennung
- Möglichkeit für Atlas-Boxen mit Elelabs-Controllern, die Firmware über Jeedom zu aktualisieren

# 03/07/2023

- Behebung eines Problems beim Senden eines Positionierungsbefehls (z. B. für Rollläden)

# 27/06/2023

- Behebung eines Problems bei der Erkennung bestimmter Module (darunter Profalux)

# 30/05/2023

- Erstversion
