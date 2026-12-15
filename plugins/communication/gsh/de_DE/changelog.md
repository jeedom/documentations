# Änderungsprotokoll Google Smart Home

>**WICHTIG**
>
>Zur Erinnerung: Wenn keine Informationen zum Update vorhanden sind, bedeutet dies, dass es sich ausschließlich um eine Aktualisierung der Dokumentation, der Übersetzung oder des Textes handelt.

# 15/12/2026

- Update der JWT-Bibliothek (Sicherheitspatch)
- Kompatibilität mit der neuen Market-API für die Konfiguration von Google Home
- Sichere Authentifizierung bei der Jeedom-Cloud über die Core-Sitzung

# 24/08/2026

- Aktualisierung der Übersetzungen
- Fehlerbehebung

# 11/06/2025

- Hinzufügen des Decoder-Typs
- Einbeziehung der verschiedenen Betriebsmodi bei einem Gerät vom Typ „Thermostat“
- Fehlerbehebung für PHP 8
- Korrektur der MFA-Verwaltung

# 06/11/2024

- Fehlerbehebung für PHP 8
- Bessere Verwaltung der Modi

# 24/10/2024

- Behebung eines Fehlers bei Geräten vom Typ „Mode“
- Korrektur bei Geräten vom Typ Thermostat
- Behebung eines Fehlers bei der Übertragung der Feuchtigkeitswerte

# 11/08/2024

- Unterstützung von Umschaltknöpfen

# 09/05/2024

- Fehlerbehebung

# 29/04/2024

- Behebung eines Fehlers in Jeedom 4.4
- Diese Version ist nur mit Jeedom 4.4 oder höher kompatibel

# 03/01/2024

- Vorbereitung auf Jeedom 4.4
- Verbesserung der Beleuchtungsunterstützung
- Fehlerbehebung
- Nur aktive Geräte anzeigen

# 14/10/2023

- Typ „Soundbar“ hinzugefügt
- Behebung eines Fehlers bei der Authentifizierung im Standalone-Modus (danke @bad)
- Verbesserung der Farbtemperatursteuerung (danke @apern)
- Fehlerbehebung

# 12/09/2022

- Behebung eines Fehlers bei der Rückmeldung der Sensoren (Achtung: Es gibt weiterhin keine Anzeige in Google Home und keine Sprachrückmeldung; man muss abwarten, bis Google die Implementierung abgeschlossen hat)
- Hinzufügung der Eco-Modus-Verwaltung für Thermostate, danke @Corentin3011

# 02/06/2022

- Optimierung des Drehvorgangs des API-Schlüssels

# 17/05/2022

- Aktualisierung der Dokumentation

# 12/05/2022

- Bessere Verwaltung der Verknüpfungsdiagramme, wenn ein Gerät/Befehl/Szenario in Google Smart Home verwendet wird
- Aktualisierung der Dokumentation

# 27/09/2021

- Möglichkeit, alle Anfragen von Google basierend auf einer Bedingung zu blockieren
- Möglichkeit, bei einer Anfrage zur Entriegelung eines Schlosses keinen Code anzugeben

# 05/04/2021

- Umstellung auf Node.js 14

# 02/03/2021

- Hinzufügen eines neuen Gerätetyps
- Möglichkeit, die automatische Drehung des API-Schlüssels zu aktivieren
- Fehlerbehebung

# 25/09/2020

- Behebung von Fehlern bei der Rückmeldung zur Alarmaktivierung

# 21/09/2020

- Verbesserte Unterstützung für Thermostate (die nicht aus dem Thermostat-Plugin stammen)
- Verbesserung des Konfigurationsfensters für Google Smart Home-Geräte
- Fehlerbehebung

# 02/08/2020

- Fehlerbehebung

# 07/07/2020

>**WICHTIG**
>
>Man muss UNBEDINGT erneut eine Synchronisierung der Geräte anfordern und die Konfiguration über Jeedom an den Market zurücksenden, damit das Plugin funktioniert

>**WICHTIG**
>
>Dieses Update ist umfangreich und kann trotz zahlreicher Tests Fehler enthalten. Wir werden alles tun, um diese so schnell wie möglich zu beheben.

- Überarbeitung des Plugins zur Unterstützung weiterer Typen (Achtung: Es können Regressionen auftreten, die während der Testphase nicht erkannt wurden)
- Hinzufügen zahlreicher Typen
- Zahlreiche Aktionen/Informationen hinzugefügt

# 25/05/2020

- Behebung eines Problems bei der Rückmeldung, wenn ein Code für die Bestellung vorliegt und dieser falsch ist
- Es wurde eine Option hinzugefügt, mit der bei einer Bestellung eine Bestätigung von Google angefordert werden kann.
- Beseitigung einer falschen Fehlermeldung beim Speichern

# 15/05/2020

- Standardmäßige Aktivierung der lokalen Ausführung

# 15/05/2020

- Umstellung auf die neuen Server (obligatorisches Update, um neue Geräte hinzufügen oder entfernen zu können)

# 07/05/2020

- Verbesserung der Installation der Nebengebäude

# 04/05/2020

- Optimierungen

# 30/04/2020

- Behebung eines Fehlers bei der Synchronisierung der Geräte

# 29/04/2020

- Fehlerbehebung

# 28/04/2020

- Fehlerbehebung
- Verschiedene Optimierungen

# 23/01/2020

- Verbesserte Unterstützung für Thermostate (Möglichkeit, beliebige Befehle für Heizen/Kühlen/Aus zu wählen)
- Unterstützung der Farbtemperatur
- Vorbereitung der Unterstützung für die Synchronisation ohne Cache

# 11/12/2019

- Verbesserung der Lüfterunterstützung (derzeit nur Ein/Aus)
- Unterstützung für Dunstabzugshauben hinzugefügt
- Aktualisierung der Dokumentation

# 15/10/2019

- Automatische Übermittlung der Konfiguration an den Market während der Installation

# 26/08/2019

- Fehlerbehebung

# 23/08/2019

- Aktualisierung der Dokumentation

# 08/06/2019

- Aktualisierung der Dokumentation

# 03/06/2019

- Fehlerbehebung
- Aktualisierung der Dokumentation
- Ergänzung von Informationen zum Status des Abonnements für Sprachdienste

# 31/05/2019

- Aktualisierung der Dokumentation
- Fehlerbehebung
- Typ hinzufügen
- Möglichkeit, beim Klicken auf das NOK-Label Informationen zu den erforderlichen generischen Typen anzuzeigen
- WICHTIG: Ab dem 01.06.2019 sind Sprachdienste kostenpflichtig. Ihren Status können Sie auf Ihrer Profilseite im Market unter dem Reiter „Meine Dienste“ einsehen.

# 13/05/2019

- Aktualisierung der Dokumentation

# 09/05/2019

- Umkehrung der Rollladenumkehr (zur Anpassung an Google)
- Fehlerbehebung
- Unterstützung neuer Gerätetypen
- verschiedene Verbesserungen

# 24/04/2019

- Fehlerbehebung

# 08/02/2019

- Unterstützung der Alarmmodi auf der Jeedom-Seite (funktioniert auf der Google-Seite noch nicht...)
- Hinzufügen der Umkehrfunktion für Rollläden und Jalousien
- Fernseher hinzufügen (erfordert Jeedom 3.3.x oder höher)
- Hinzufügen der Lautstärkeregelung und der Mediensteuerung (Stopp, Pause, Wiedergabe, Nächster, Vorheriger) für den Lautsprechertyp (erfordert Jeedom 3.3.x oder höher)
- Behebung eines Problems, bei dem die Übertragung beim Deaktivieren eines Geräts nicht deaktiviert wurde

# 07/01/2018

- Aktualisierung der Dokumentation
- Hinzufügen einer Option zum Umkehren des Öffnens/Schließens der Rollläden
- Erweiterung der Thermostat-Optionen
- Unterstützung des Report-Status
- Unterstützung einer Bestätigung bei einer Aktion (Achtung: Der Validierungsmodus weist auf Google-Seite einen Fehler auf, der Code-Modus funktioniert)
- Hinzufügen von Sensoren (funktioniert noch nicht, keine Dokumentation seitens Google)
- Jalousien hinzufügen
- Fenster hinzufügen (funktioniert noch nicht, keine Dokumentation seitens Google)
- Hinzufügen von Türen (funktioniert noch nicht, keine Dokumentation seitens Google)

# 25/11/2018

- Aktualisierung der Dokumentation

# 04/10/2018

- Unterstützung für Rollläden (Achtung: Dies ist seitens Google inoffiziell)

# 31/07/2018

- Fehlerbehebung

# 17/07/2018

- Aktualisierung der Dokumentation

# 10/07/2018

- Fehlerbehebung

# 06/07/2018

- Fehlerbehebung
