# Unifi Protect-Plugin

## Beschreibung

Plugin zur Anbindung von Jeedom an Unifi Protect

>**WICHTIG**
>
>Es gibt keine offizielle API für Unifi Protect, daher kann es vorkommen, dass das Plugin nach einem Update von Unifi Protect von einem Tag auf den anderen nicht mehr funktioniert. Jeedom kann in keinem Fall dafür haftbar gemacht werden und ist auch nicht verpflichtet, dies zu beheben.

## Kompatibilität

Hier finden Sie [hier](https://compatibility.jeedom.com/index.php?v=d&p=home&plugin=unifiprotect) Liste der mit dem Plugin kompatiblen Module

## Einrichtung des Plugins

Nach der Installation des Plugins müssen Sie es lediglich aktivieren. In den Einstellungen des Plugins müssen einige Parameter eingegeben werden:

- **Unifi Protect-Controller**: Geben Sie den Pfad zu Ihrem Unifi-Controller ein (in den meisten Fällen reicht die IP-Adresse aus).
- **Unifi Protect-Benutzer**: Geben Sie hier einen lokalen Benutzernamen ein (der Benutzer kann in Unifi Protect als „Limited Admin“ mit der Berechtigung „View only“ eingerichtet sein)
- **Unifi Protect-Passwort**: Geben Sie hier das Passwort des Benutzers ein
- **Aktualisierungsrate**: Häufigkeit der Informationsanfragen an den Controller (je niedriger der Wert, desto mehr Ressourcen werden auf diesem verbraucht; bitte beachten Sie dies, wenn Sie UDM-Pro verwenden)
- **Ereignisse nicht erfassen**: Die Ereignisse der Kameras werden nicht erfasst (dadurch werden weniger Ressourcen verbraucht, aber Sie erhalten keine Benachrichtigungen bei der Erkennung von Bewegungen, Personen, Fahrzeugen usw.).
- **Unifi Protect-Geräte suchen**: Startet die Synchronisierung mit Unifi Protect

>**WICHTIG**
>
>Wenn Sie das Kamera-Plugin installiert haben, richtet das Unifi Protect-Plugin die Kameras automatisch im Kamera-Plugin ein

## Rückmeldung

### Steuergerät

- Status
- Verfügbarkeit
- Das letzte Mal gesehen
- SSH aktiv (SSH-Verbindung zum Controller möglich)
- Fehlercode
- CPU-Auslastung
- CPU-Temperatur (falls möglich)
- Speichernutzung
- Verwendung von tmpfs
- Festplattennutzung

### Kamera

- Vernetzt
- Status
- Das letzte Mal gesehen
- Aufzeichnung (Nimmt die Kamera gerade auf?)
- Aktuelles
- Letzter Termin der Veranstaltung
- Letzter Ereigniswert (sofern es sich um ein Smart Event handelt)
- Aufnahmemodus: *Immer*, *Nie*, *Zeitplan*, *Erkennungen*, *Adaptiv* sowie die Möglichkeit, die Konfiguration zu ändern.
