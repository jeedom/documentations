# DynDNS-Plugin

Mit diesem Plugin lässt sich ein dynamischer DNS-Dienst (dyndns, noip, duckdns usw.) aktualisieren.

# Einrichtung des Plugins

Nachdem Sie das Plugin heruntergeladen haben, müssen Sie es lediglich aktivieren – es sind keine weiteren Einstellungen erforderlich.

![dyndns](../images/dyndns.PNG)

# Konfiguration der Geräte

Die Konfiguration der Dyndns-Geräte ist über das Plugin-Menü zugänglich:

![dyndns2](../images/dyndns2.PNG)

So sieht die Seite des Dyndns-Plugins aus (hier bereits mit einem Gerät):

![dyndns3](../images/dyndns3.PNG)

Sobald Sie auf einen davon klicken, erhalten Sie:

![dyndns4](../images/dyndns4.PNG)

Hier finden Sie alle Einstellungen für Ihre Geräte:

-   **DynDNS-Gerätename**: Name Ihres DynDNS-Geräts,
-   **Übergeordnetes Objekt**: Gibt das übergeordnete Objekt an, zu dem das Gerät gehört,
-   **Kategorie**: Die Kategorien des Geräts (es kann mehreren Kategorien angehören),
-   **Aktivieren**: Damit können Sie Ihre Geräte aktivieren,
-   **Sichtbar**: Macht Ihre Geräte auf dem Dashboard sichtbar,
-   **Dienst**: Der Name des verwendeten Dienstes (dyndns.org, noip.com)
-   **Hostname**: Vollständiger Name des zu aktualisierenden DNS-Eintrags (z. B. toto.ddns.net)
-   **Benutzername**: Benutzername für den betreffenden Dienst
-   **Passwort**: Passwort für den betreffenden Dienst
-   **Token**: Für DuckDNS verwendetes Token
-   **IPv6**: Ihr **Dienst** unterstützt IPv6. Wählen Sie aus, ob Sie Ihren **Hostname**-Eintrag vom Typ AAAA aktualisieren möchten.

Nachfolgend finden Sie eine Liste der Befehle:

-   **Name**: Der Name, der auf dem Dashboard angezeigt wird,
-   **Anzeigen**: Ermöglicht die Anzeige der Daten auf dem Dashboard,
-   **Testen**: Ermöglicht das Testen des Befehls

> **Hinweis**
>
> Jeedom überprüft alle 15 Minuten die externe IP-Adresse. Sollte sich diese geändert haben, wird der DNS-Eintrag aktualisiert.

> **Wichtig**
>
> Das Plugin bietet eine Funktion, mit der Sie eine Aktualisierung erzwingen können. Achten Sie darauf, diese Funktion nicht zu häufig zu nutzen, da Sie sonst vorübergehend vom DNS-Dienst gesperrt werden könnten.

> **Hinweis**
>
> Wenn Sie OVH nutzen, beachten Sie bitte, dass der Benutzername die Form „meine-domain.com-identifiant“ hat, während die Domain tatsächlich die Form „mein-dynHost.meine-domain.com“ hat.

> **IPv6**
>
> Sie müssen in Ihrem **Dienst** einen DNS-Eintrag vom Typ AAAA für Ihren **Hostnamen** eingerichtet haben.
> Nicht alle **Dienste** unterstützen IPv6 oder stellen Informationen dazu bereit.
