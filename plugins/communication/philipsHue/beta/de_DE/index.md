# Philips Hue-Plugin

# Beschreibung

Mit diesem Plugin können Sie Ihr Philips Hue-System in Jeedom integrieren. Das Plugin bietet die Möglichkeit, bis zu zwei Philips Hue-Brücken gleichzeitig zu steuern.

# Konfiguration

## Einrichtung des Plugins

Wie jedes Jeedom-Plugin muss auch das **Philips Hue**-Plugin nach der Installation aktiviert werden.

Sobald das Plugin aktiviert ist, müssen Sie die IP-Adresse eingeben, unter der Ihre Philips Hue-Bridge erreichbar ist. Normalerweise sollte das Plugin Sie bei der ersten Synchronisierung auffordern, die Taste an der Bridge zu drücken.

>**TIPP**
>
>Sie können bis zu 2 Philips Hue-Brücken registrieren, die gleichzeitig mit Jeedom kommunizieren können.

Das **Philips Hue**-Plugin verwendet einen eigenen Daemon, um ständig mit der/den Philips Hue-Brücke(n) in Verbindung zu bleiben. Den Status können Sie auf der Konfigurationsseite des Plugins überprüfen.


## Kompatibilität

Alle Module, die mit der Hue-Bridge kompatibel sind, sind auch mit dem Jeedom-Plugin kompatibel.

## Konfiguration der Geräte

Um auf die verschiedenen **Philips Hue**-Geräte zuzugreifen, gehen Sie zum Menü **Plugins → Kommunikation → Philips Hue**.

# Übergang

Ein etwas spezieller Befehl, der für die Verwendung in einem Szenario konzipiert ist. Er ermöglicht es, die Dauer des Übergangs vom aktuellen Zustand zum nächsten Befehl in Sekunden festzulegen.

Beispielsweise möchten Sie vielleicht morgens den Sonnenaufgang innerhalb von 3 Minuten simulieren. In Ihrem Szenario müssen Sie daher lediglich den Befehl „transition“ mit folgendem Befehl aufrufen: ``180`` als Parameter eingeben und anschließend den Befehl „Farbe“ für die gewünschte Farbe aufrufen.
