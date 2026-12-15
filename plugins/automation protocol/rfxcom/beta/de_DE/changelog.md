# RFXcom-Änderungsprotokoll

>**WICHTIG**
>
>Zur Erinnerung: Wenn keine Informationen zum Update vorhanden sind, bedeutet dies, dass es sich ausschließlich um eine Aktualisierung der Dokumentation, der Übersetzung oder des Textes handelt.

- Code-Bereinigung

# 21/11/2024

- Behebung eines Fehlers, der zu überfüllten Protokollen führen konnte

# 27/07/2024

- Debian 12-Kompatibilität hinzugefügt (Jeedom-Version 4.4.7 für Debian 12 erforderlich)
- Korrektur bei der Beendigung des Daemons im Falle eines Konfigurations- oder Verbindungsproblems mit rfxcom

# 11/06/2024

- Das Plugin ist hinsichtlich der RFXCOM-Firmware weniger streng (veraltete Firmware wird zugelassen)
- Überarbeitung des Daemons zur Behebung eines Speicherlecks unter Debian 11 (danke an @Mips2648)

# 03/01/2024

- Vorbereitung auf Jeedom 4.4

# 26/09/2022

- Behebung eines Problems, das auftrat, wenn der Benutzer die Aktivierung der Protokolle fest im ROM des RFXCOM gespeichert hatte

# 07/02/2022

- Behebung des Problems bei der Installation von Abhängigkeiten unter Jeedom 4.2

# 03/02/2022

- Behebung des Problems bei der Installation von Abhängigkeiten unter Jeedom 4.2
- Fehlerbehebung bei Modulen vom Typ 0x71 (danke @Doubledom)

# 08/02/2021

- Möglichkeit, bei der Verarbeitung von Informationen eines Geräts nur bestimmte Pakettypen zuzulassen (seltener Fall)
- Behebung eines Fehlers in der Konfiguration 0x1A: Somfy RTS-Motor, der in bestimmten Fällen möglicherweise nicht angezeigt wurde.

# 07/01/2020

- Fehlerbehebung und Optimierung (danke @Doubledom)

# 07/12/2020

- Behebung eines Fehlers bei Somfy-Geräten (ID 8 statt 6)

# 03/12/2020

- Behebung von Fehlern im Aktualisierungsprozess
- Korrektur der Windrichtung (um das Zehnfache zu hoch)

# 01/12/2020

- Fehlerbehebungen

# 29/11/2020

- Behebung von Fehlern bei der Anzeige des Zustands der Batterie
- Behebung von Fehlern bei der Steuerung der MCZ-Öfen mit zwei Lüftern
- Fehlerbehebungen

# 26/11/2020

- Komplette Überarbeitung des Plugin-Daemons
- Umstellung auf Python 3
- Umfassende Unterstützung aller RFXcom-Module

ACHTUNG: Dieses Update ist wichtig und erfordert eine erneute Installation der Abhängigkeiten. Möglicherweise müssen auch bestimmte Sensoren erneut eingebunden werden.

# 27/05/2019

- Fehlerbehebung

# 02/10/2019

- Verbesserung der Funktion zur Erkennung des RFXCOM-Anschlusses

# 16/05/2019

- Behebung eines Fehlers in der Benutzeroberfläche

# 03/05/2019

- Entfernung der Halterung für den MCZ 3-Lüfter

# 30/04/2019

- Fehlerbehebung

# 29/04/2019

- Behebung eines Fehlers, wenn die Protokollierungsstufe auf „Keine“ gesetzt ist
- Halterung für den MCZ 3 Fan
- Aktualisierung der Dokumentation

# 08/10/2018

- Korrektur des Vergleichs zwischen „expected“ und „wanted“ – Protokolle in Kleinbuchstaben

# 08/10/2018

- Überarbeitung des Daemon-Starts (von Sarakha)
- Kompatibel mit der neuesten RFXCOM-Version (von Sarakha)
- Trennung des Socket-Listeners und des RFXCOM-Schlüssels in separate Threads (von Sarakha)

# 14/04/2018

- Behebung eines Fehlers, durch den der Daemon bestimmte Nachrichten möglicherweise überspringen konnte, wenn diese vor dem Versand an Jeedom gleichzeitig mit demselben Pakettyp eintrafen

# 17/03/2018

- Aktualisierung der Dokumentation

# 28/02/2018

- Behebung eines Fehlers beim Wechsel der Batterie

# 01-12-2017

- Die Befehle für Module vom Typ Fernbedienung lauten
automatisch erstellt
