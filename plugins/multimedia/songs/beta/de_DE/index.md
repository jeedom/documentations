# Sound-Plugin

Mit diesem Plugin können Sie bestimmte TTS-Anfragen (die über den Jeedom-TTS-Dienst laufen und ausschließlich über diesen) abfangen und durch eine Audiodatei Ihrer Wahl ersetzen.

# Konfiguration

Dieses Plugin erfordert keine besondere Konfiguration.

# Ton hinzufügen

Gehen Sie einfach unter „Plugins“ → „Multimedia“ → „Sounds“ auf **Hinzufügen** und dann:

- **Name der Audiodatei**: Name der Audiodatei, damit man sie leicht wiederfinden kann.
- **ID*: Kennung des Sounds; es wird empfohlen, hier nur Buchstaben oder Zahlen einzugeben. Diese Kennung muss in der TTS-Anfrage verwendet werden.
- **Töne**: Den abzuspielenden Ton senden (die Dateiendung muss ``mp3``(maximal 50 MB).

# Verwendung

Sobald Sie Ihren Ton hinzugefügt haben, können Sie ihn in die TTS-Nachricht einfügen ``#id#`` *(wobei „id“ die Kennung des zuvor erstellten Sounds ist)*.
