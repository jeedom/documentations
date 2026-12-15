# Enphase Envoy-Plugin

Plugin zur Übertragung von Photovoltaik-Daten von Envoy-Gateways

# Konfiguration

## Vor Firmware-Version 7

Um das Plugin zu konfigurieren, müssen folgende Angaben gemacht werden:

- IP-Adresse des Gateways
- Passwort des Senders (sofern dieses nicht geändert wurde, handelt es sich um die letzten 6 Zeichen der Seriennummer.)

Wenn Sie anschließend auf die Schaltfläche „Synchronisieren“ klicken, werden alle Geräte automatisch angelegt.

# Firmware V7

Wenn Sie Firmware-Version 7 verwenden, können Sie das Token entweder selbst abrufen, indem Sie [die](https://entrez.enphaseenergy.com/): Melden Sie sich an, klicken Sie dann auf „Create access token“ und kopieren Sie den JWT-Code in die Konfiguration des Jeedom-Plugins (Achtung: Wir wissen derzeit nicht, ob dieser Code unbegrenzt gültig ist oder nur für einige Monate). **ODER** Sie geben Ihren Enphase-Benutzernamen unter „[v7] Benutzername“, Ihr Passwort unter „[v7] Passwort“ und schließlich die Seriennummer Ihres Gateways unter „[v7] Seriennummer des Envoy“ ein. Mit diesen Informationen ruft Jeedom den Token bei Bedarf automatisch ab.

# Zurückgemeldete Informationen

Das Plugin ermöglicht die Übermittlung folgender Informationen (sofern Sie über ein Envoy-s Metered verfügen):

- Allgemeines (Aktualisierung jede Minute)
    - Anzahl der Mikro-Wechselrichter
    - Anzahl der Batterien
    - Batteriestatus (Lade-/Entlade-/Ruhezustand)
    - % der Ladung der Batterie
    - Batterie-Leistung (in W)
    - Sofortleistung (in W)
    - Tagesproduktion (in Wh)
    - Stromerzeugung der letzten 7 Tage (in Wh)
    - Erzeugung seit Inbetriebnahme (in Wh)
    - Momentane Gesamtleistung (in W)
    - Tagesverbrauch (in Wh)
    - Verbrauch der letzten 7 Tage (in Wh)
    - Verbrauch seit Inbetriebnahme (in Wh)
    - Momentane Nettoleistung (in W)
    - Netto-Verbrauch des Tages (in Wh)
    - Nettoverbrauch der letzten 7 Tage (in Wh)
    - Netto-Verbrauch seit Inbetriebnahme (in Wh)
- Für jeden Mikro-Wechselrichter (Aktualisierung alle 5 Minuten)
    - Bereitgestellt (Ja/Nein)
    - Kommunikation (Ja/Nein)
    - Produktion (Ja/Nein)
    - Leistung (in W)
    - Maximale Leistung (in W)
- Für jede Batterie (Aktualisierung alle 5 Minuten)
    - Bereitgestellt (Ja/Nein)
    - Kommunikation (Ja/Nein)
    - Produktion (Ja/Nein)
    - Leistung (in W)
    - Maximale Leistung (in W)
    - Auslastung in %
    - Maximale Temperatur (in °C)
