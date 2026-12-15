# Spotify Connect-Plugin

Mit diesem Plugin können Sie den Status von Spotify-Connect-Playern abrufen und diese über Jeedom steuern.

# Konfiguration

## Einrichtung des Plugins

Wie jedes Jeedom-Plugin muss auch das **Spotify Connect**-Plugin nach der Installation aktiviert werden. Nach der Aktivierung müssen Sie Jeedom mit Ihrem Spotify-Konto verknüpfen. Gehen Sie dazu auf „Plugins“ -> „Plugin-Verwaltung“ -> „Spotify“ und klicken Sie auf die Schaltfläche, um eine Verknüpfung mit einem Benutzerkonto herzustellen.

### Leser-Entdeckungen

Spotify Connect-Player werden bei der Verwendung automatisch erkannt. Sie müssen also lediglich die Wiedergabe eines Mediums auf dem Spotify Connect-Gerät starten und 30 Sekunden warten, bis der Player automatisch in Jeedom angezeigt wird.

Sie haben außerdem die Möglichkeit, auf die Schaltfläche **„Player-Liste synchronisieren“** zu klicken, um diese Erkennung zu erzwingen.

### Abfragefrequenz

Um möglichst viele Ressourcen zu sparen, verwendet das Plugin je nach Status der Spotify Connect-Geräte zwei unterschiedliche Aktualisierungsraten:

- **Es wird derzeit kein Titel abgespielt**: Das Plugin fragt die Spotify-Server mit der standardmäßigen **Aktualisierungsfrequenz** von 20 Sekunden ab.
- **Mindestens ein Gerät wird gerade wiedergegeben**: Das Plugin fragt dann die Spotify-Server in kürzeren Abständen ab (**Aktualisierungsintervall während der Wiedergabe** standardmäßig auf 5 Sekunden eingestellt).

>**WICHTIG**
>
>Wir empfehlen Ihnen, diese Einstellungen nicht zu ändern, da Ihr Spotify-Konto sonst aufgrund einer zu hohen Abfragefrequenz für mehrere Dutzend Minuten gesperrt werden könnte.

### Verknüpfung von Benutzerkonten

Das Plugin ermöglicht die Verbindung zu zwei verschiedenen Spotify Connect-Konten.

Dazu müssen Sie lediglich das Kontrollkästchen aktivieren, um den Benutzer freizuschalten, und anschließend speichern. Klicken Sie dann bei jedem Benutzer auf die Schaltfläche **Mit Jeedom verbinden**, um die Verbindung zwischen Spotify und Jeedom herzustellen.

### Sonderfall Chromecast

Normalerweise ist es nicht möglich, über das Plugin die Wiedergabe auf einem Spotify Connect-Gerät zu starten *(dies ist eine Einschränkung von Spotify)* – außer bei Geräten vom Typ **Chromecast**.

Da Spotify es Drittanbieter-Apps nicht erlaubt, die Wiedergabe auf einem Chromecast-Gerät zu starten, müssen Sie die folgenden Schritte befolgen, um die beiden erforderlichen Cookies *(mit dem Google Chrome-Browser)* abzurufen:

- Termin [unter dieser Adresse](https://open.spotify.com/) und melden Sie sich gegebenenfalls an,
- Drücken Sie die Taste F12 auf der Tastatur und wechseln Sie dann im sich öffnenden Fenster zur Registerkarte **Anwendung**,
- Vergewissern Sie sich, dass Sie sich unter **Speicher → Cookies → https://open.spotify.com** im Menü auf der linken Seite,
- Führen Sie eine Suche über das Feld **Suche/Filter** durch, indem Sie ``sp_``,
- Endlich die Werte der Cookies abrufen ``sp_key`` und ``sp_dc`` und tragen Sie diese in die dafür vorgesehenen Felder in der Plugin-Konfiguration ein.

>**WICHTIG**
>
>Diese Funktion ist weder von Spotify zugelassen noch von Google dokumentiert und kann daher von Jeedom SAS nicht offiziell unterstützt werden. Sie funktioniert bei weniger als 50 % der Nutzer (abhängig von einem externen Parameter, den wir leider nicht definieren können).

>**WICHTIG**
>
>Diese Cookies sind benutzerspezifisch. Daher muss der Vorgang für jeden Nutzer wiederholt werden, wobei man sich jedes Mal beim jeweiligen Spotify-Konto anmelden muss.

## Konfiguration der Geräte

**Spotify Connect**-Geräte verfügen über keine spezifischen Einstellungen, mit Ausnahme von Geräten vom Typ **Chromecast**, die – wie bereits erwähnt – als einzige in der Lage sind, die Wiedergabe von Medien zu steuern.

Für diese Geräte müssen Sie daher deren IP-Adresse angeben, nachdem Sie sich vergewissert haben, dass Sie die erforderlichen Cookies in der Plugin-Konfiguration korrekt eingegeben haben (siehe Abschnitt **Sonderfall Chromecast**).

Die Geräte verfügen über zwei Befehle zum Abspielen von Playlists: „Playlist abspielen“ und „URI abspielen“:

- Mit „Playlist abspielen“ können Sie auf dem Gerät eine Playlist aus Ihrer persönlichen Bibliothek abspielen lassen. Der Befehl besteht aus zwei Teilen: dem Titel der gewünschten Playlist (geben Sie den genauen Namen ohne Anführungszeichen ein) und einer Option (nur „random“ wird berücksichtigt, um die Titel in zufälliger Reihenfolge abzuspielen).
- Mit „Playlist-URI abspielen“ können Sie auf dem Gerät eine Playlist, einen Interpreten oder einen Titel abspielen, der auf Spotify verfügbar ist, indem Sie dessen URI (einen eindeutigen Code, der mit diesem Element verknüpft ist) verwenden. Um diese zu finden, klicken Sie auf der Spotify-Weboberfläche mit der rechten Maustaste auf das gewünschte Element (Titel, Interpret, Playlist ...), wählen Sie „Teilen“, halten Sie die Strg-Taste (Windows) oder die Alt-Taste (Mac) gedrückt und wählen Sie dann „Spotify-URI kopieren“. Fügen Sie die kopierte Zeichenfolge in das URI-Feld des Befehls ein.

>**WICHTIG**
>
>Das Chromecast-Gerät muss sich unbedingt im selben lokalen Netzwerk wie Jeedom befinden.
