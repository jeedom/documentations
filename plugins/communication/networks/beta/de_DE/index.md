# Plugin Networks

Mit diesem Plugin können Sie einen Ping oder einen Wake-on-LAN-Befehl an ein Netzwerkgerät senden.

# Einrichtung des Plugins

Nach dem Herunterladen des Plugins müssen Sie dieses lediglich aktivieren und die Abhängigkeiten installieren; es sind keine weiteren Konfigurationen erforderlich.

# Konfiguration der Geräte

Die Konfiguration der Networks-Geräte ist über das Plugin-Menü zugänglich:

![Netzwerke2](../images/networks2.PNG)

Hier finden Sie alle Einstellungen für Ihre Geräte:

- **Gerätename**: Name Ihres Networks-Geräts,
- **Übergeordnetes Objekt**: Gibt das übergeordnete Objekt an, zu dem das Gerät gehört,
- **Kategorie**: Die Kategorien des Geräts (es kann mehreren Kategorien angehören),
- **Aktivieren**: Damit können Sie Ihre Geräte aktivieren,
- **Sichtbar**: Macht Ihre Geräte auf dem Dashboard sichtbar,
- **IP-Adresse**: IP-Adresse, die angepingt werden soll,
- **MAC-Adresse (WOL)**: MAC-Adresse für Wake-on-LAN,
- **IP-Broadcast (WOL)**: IP-Broadcast-Adresse des Netzwerks zum     Senden des Wake-on-LAN-Befehls,
- **Ping-Methode**: Auswahl der Ping-Methode: *IP* (normal), *ARP* (vorzuziehen für Smartphones und Geräte, die in den Ruhezustand wechseln), *PORT* (um zu testen, ob ein Port offen ist)
- **Timeout**: Timeout einer Anfrage in Sekunden. Achtung: Das bedeutet nicht, dass die Anfrage zwangsläufig bis zum Ablauf des Timeouts wartet. Wenn vor Ablauf des Timeouts eine negative Antwort eintrifft, gilt diese weiterhin als gültige Antwort.
- **Maximale Anzahl von Versuchen bei Fehlschlag**: Maximale Anzahl von Versuchen bei Fehlschlag zwischen 1 und 10. Bei Erfolg wird das Plugin sofort beendet.
- **TTL**: Nur bei der *IP*-Methode. Time-to-live, mögliche Werte sind:
  - 0: gleicher Host
  - 1: gleiche Subnetze
  - 32: dieselbe Website
  - 64: gleiche Region
  - 128: gleicher Kontinent
  - 256: keine Begrenzung
Wenn Sie eine Fehlermeldung vom Typ „Time to live exceeded“ erhalten, müssen Sie diesen Wert erhöhen. Ist das Feld leer, beträgt der Wert 255. Beachten Sie, dass bei bestimmten Konfigurationen (z. B. Docker) der Wert 255 nicht zulässig ist; in diesem Fall müssen Sie den Wert verringern.
- **Port**: Port, den Sie anpingen müssen, wenn Sie sich im Modus „Ping auf einen Port“ befinden (Beispiel: 8080 für 192.168.0.12:8080),
- **Automatische Aktualisierung (cron)**: cron, der die Häufigkeit des Pings festlegt,

> **Hinweis**
>
> Jeedom überprüft (standardmäßig) jede Minute den Ping der IP-Adresse.

> **Wichtig**
>
> Wenn Sie die MAC-Adresse und die Broadcast-Adresse nicht angeben, steht Ihnen die Wake-on-LAN-Funktion nicht zur Verfügung.

> **Hinweis**
>
> Die MAC-Adresse muss folgendes Format haben: 5E:FF:56:A2:AF:15
