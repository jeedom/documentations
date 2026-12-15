# Plugin „Click Link“

Dieses Plugin ermöglicht die Verwaltung von Verknüpfungen und Ereignissen direkt über die Jeedom-Benutzeroberfläche. Sie können beispielsweise einen Befehl erstellen, der ein Modalfenster (Dialogfenster) mit einer Ansicht Ihrer Kameras öffnet. So können Sie, wenn jemand an Ihrer Tür klingelt, die Kamera am Eingang auf Ihrem Jeedom anzeigen lassen.

# Einrichtung des Plugins

Nachdem Sie das Plugin heruntergeladen haben, müssen Sie es lediglich aktivieren – es sind keine weiteren Einstellungen erforderlich.

![clink1](../images/clink1.PNG)

# Konfiguration der Geräte

Die Konfiguration der Clink-Geräte erfolgt über das Menü **Plugins**:

![clink2](../images/clink2.PNG)

So sieht die Seite des Plugins **Clink** aus (mit bereits einem Gerät):

![clink3](../images/clink3.PNG)

Sobald Sie auf einen davon klicken, erhalten Sie:

![clink4](../images/clink4.PNG)

Hier finden Sie alle Einstellungen für Ihre Geräte:

-   **Name des Clink-Geräts**: Name Ihres Clink-Geräts.
-   **Übergeordnetes Objekt**: Gibt das übergeordnete Objekt an, zu dem das Gerät gehört.
-   **Aktivieren**: Damit können Sie Ihre Geräte aktivieren.
-   **Sichtbar**: Macht Ihre Geräte auf dem Dashboard sichtbar.

Nachfolgend finden Sie eine Liste der Befehle:

-   **Name**: Der Name, der auf dem Dashboard angezeigt wird,
-   **Modus**: Der Anzeigemodus des Elements (in einem Modalfenster, in einem neuen Fenster oder im aktuellen Fenster)

   > **HINWEIS**
>
   > Auf Mobilgeräten haben „neues Fenster“ und „aktuelles Fenster“ dieselbe Funktion: Der Link wird im aktuellen Fenster geöffnet.

-   **Typ**: Art des zu öffnenden Elements (Ansicht, Design, Panel oder URL).
-   **Name**: Option je nach dem ausgewählten Element, das geöffnet werden soll.
-   **Benutzerfilter**: Ermöglicht es, das Element nur dann zu öffnen, wenn dieser Benutzer angemeldet ist.

-   **Seitenfilter**: Ermöglicht es, das Element nur dann zu öffnen, wenn man sich auf der angegebenen Seite befindet.

    > **HINWEIS**
>
    > In der mobilen Version hat diese Option keine Funktion.

-   **Schnittstellenfilter**: Ermöglicht es, das Element nur in der Mobil-/Desktop-Version oder in beiden Versionen zu öffnen.
-   **Anzeigen**: Ermöglicht die Anzeige der Daten auf dem Dashboard.
-   **Testen**: Ermöglicht das Testen des Befehls.
-   **Löschen** (Minuszeichen -): Damit können Sie den Befehl löschen.

> **WICHTIG**
>
> Man darf auf keinen Fall dieselbe Ansicht in sich selbst öffnen, das Gleiche gilt für die Designs!

> **WICHTIG**
>
> Auf Mobilgeräten kann das Öffnen einer URL nicht wie bei den Designs in einem Modal-Fenster erfolgen.

> **WICHTIG**
>
> Nicht alle URLs können in einem Modal-Fenster geöffnet werden; dies hängt von der jeweiligen Website ab *(Beispiel: google.fr kann nicht in einem Modal-Fenster geöffnet werden)*. Beachten Sie außerdem, dass bei Verwendung von HTTPS die Website, die im Modal-Fenster geöffnet werden soll, unbedingt ebenfalls über HTTPS erreichbar sein muss.
