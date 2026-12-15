# E-Mail-Plugin

Plugin zum Senden und Empfangen von E-Mails:

-   **Versand**: aus einem Szenario, einer Interaktion oder einem anderen Jeedom-Element heraus, per SMTP, Sendmail, Qmail, der PHP-Funktion mail() oder dem Jeedom-Cloud-Dienst
-   **Empfang**: Überwachung eines IMAP-Postfachs; jede neue E-Mail aktualisiert Info-Befehle, die Szenarien auslösen können
-   **OAuth2-Authentifizierung** für Google (Gmail, Google Workspace) und Microsoft (Microsoft 365, Outlook.com, Hotmail), sowohl beim Senden als auch beim Empfangen

# Einrichtung des Plugins

Nachdem Sie das Plugin installiert haben, aktivieren Sie es und starten Sie die Installation der Abhängigkeiten, falls Jeedom Sie dazu auffordert.

![E-Mail 1](../images/mail1.PNG)

Die Konfigurationsseite ist über **Plugins → Plugin-Verwaltung → Mail** oder über die Schaltfläche **Konfiguration** auf der Plugin-Seite erreichbar. Für den einfachen Versand per Passwort sind keine Einstellungen erforderlich. Sie enthält:

-   **Daemon**: Status des Daemons für den E-Mail-Empfang. Er wird nur gestartet, wenn bei mindestens einem Gerät der Empfang aktiviert ist; andernfalls wird er als „OK“ angezeigt, zusammen mit der Meldung „Kein Gerät im Empfangsmodus“.
-   **Interner Socket-Port**: Lokaler Port, den Jeedom für die Kommunikation mit dem Daemon verwendet (standardmäßig 55072). Nur ändern, wenn ein Konflikt mit einem anderen Plugin auftritt.
-   **Google OAuth2-Anwendung**: Client-ID und Geheimcode der Google-Anwendung, die ausschließlich für die Google OAuth2-Authentifizierung benötigt werden
-   **Microsoft OAuth2-Anwendung**: Anwendungs-ID und Mandant der Microsoft-Anwendung, die ausschließlich für die Microsoft OAuth2-Authentifizierung erforderlich sind

Die Erstellung dieser Anwendungen wird im folgenden Kapitel „OAuth2-Authentifizierung“ ausführlich beschrieben.

Der Daemon hat ein eigenes Protokoll, `mail_daemon`, zusätzlich zum Protokoll `mail` des Plugins.

# Konfiguration der Geräte

Die Konfiguration der Mail-Geräte ist über das Plugin-Menü zugänglich:

![E-Mail 2](../images/mail2.PNG)

So sieht die Seite des Mail-Plugins aus (hier bereits mit einer E-Mail; über die Schaltfläche „Hinzufügen“ können Sie beliebig viele E-Mails hinzufügen). Die Schaltfläche „Konfiguration“ öffnet die Konfigurationsseite des Plugins:

![E-Mail 3](../images/mail3.PNG)

Sobald Sie auf einen davon klicken, erhalten Sie:

![mail4](../images/mail4.PNG)

Hier finden Sie alle Einstellungen für Ihre Geräte:

-   **Name des E-Mail-Geräts**: Name Ihres E-Mail-Geräts
-   **Übergeordnetes Objekt**: Gibt das übergeordnete Objekt an, zu dem das Gerät gehört
-   **Aktivieren**: Damit können Sie Ihre Geräte aktivieren
-   **Sichtbar**: Macht Ihre Geräte auf dem Dashboard sichtbar
-   **Absendername**: Name des E-Mail-Absenders (z. B.: Jeedom)
-   **Absender-E-Mail**: E-Mail-Adresse des Absenders (z. B.: <jeedom@moi.fr>)
-   **Authentifizierung**: Passwort, Google (OAuth2) oder Microsoft 365 / Outlook (OAuth2). Sie wird sowohl für den SMTP-Versand als auch für den IMAP-Empfang verwendet, siehe Kapitel „OAuth2-Authentifizierung“ weiter unten
-   **Versandart**: Art des E-Mail-Versands:
    -   Jeedom Cloud: Keine Konfiguration erforderlich, Versand von E-Mails über den Jeedom-Cloud-Dienst, derzeit in der Beta-Phase, begrenzt auf 5 E-Mails pro Tag
    -   SMTP: Der gängigste Modus zum Versenden von E-Mails
    -   Sendmail
    -   Qmail
    -   Mail()\[PHP-Funktion\]: verwendet die [Standard-Sendefunktion von PHP, window="\_blank"](http://fr.php.net/manual/fr/function.mail.php), erfordert die Konfiguration des Betriebssystems

Abgesehen von der SMTP-Option erfordern die anderen Optionen eine Konfiguration des Betriebssystems (Linux), um funktionieren zu können. Mit anderen Worten: Standardmäßig funktioniert nur die SMTP-Funktion; die anderen sind Experten vorbehalten, die diese Optionen bei Bedarf selbst konfigurieren können.

Auf der Registerkarte „SMTP-Konfiguration“ können Sie die Daten des E-Mail-Servers eingeben, den Sie verwenden möchten.

![E-Mail-Screenshot 3](../images/mail_screenshot3.jpg)

Hier sind einige Beispiele für die wichtigsten E-Mail-Anbieter:

-   **Gmail**
    -   SMTP-Server: smtp.gmail.com
    -   SMTP-Port: 587
    -   SMTP-Sicherheit: TLS
-   **Hotmail**
    -   SMTP-Server: smtp.live.com
    -   SMTP-Port: 587
    -   SMTP-Sicherheit: TLS
-   **iCloud**
    -   SMTP-Server: smtp.me.com
    -   SMTP-Port: 25
-   **Yahoo.com**
    -   SMTP-Server: smtp.mail.yahoo.com
    -   SMTP-Port: 465
    -   SMTP-Sicherheit: SSL

> **Wichtig**
>
> Google und Microsoft schränken den Zugriff per Passwort zunehmend ein. Verwenden Sie für Gmail, Google Workspace, Microsoft 365, Outlook.com und Hotmail die OAuth2-Authentifizierung.

Die Felder „SMTP-Benutzer“ und „SMTP-Passwort“ entsprechen den Anmeldedaten Ihres E-Mail-Kontos. Bei der OAuth2-Authentifizierung werden diese Felder ausgeblendet: In diesem Fall wird die Identität des angemeldeten Kontos verwendet.

Über die Registerkarte „Befehle“ können Sie Befehle hinzufügen, die den E-Mail-Adressen entsprechen, an die Sie mit Jeedom E-Mails senden möchten:

![E-Mail-Screenshot 4](../images/mail_screenshot4.jpg)

-   **Bezeichnung**: Bezeichnung des Befehls
-   **E-Mail**: Die E-Mail-Adresse, an die die Nachricht gesendet werden soll. Sie können mehrere Adressen angeben, indem Sie diese durch Kommas trennen,
-   **Erweiterte Konfiguration** (kleine Zahnräder): Ermöglicht     die Anzeige der erweiterten Konfiguration der Steuerung (Protokollierungsmethode, Widget usw.)
-   **Testen**: Ermöglicht das Testen des Befehls,
-   **Löschen** (Minuszeichen): Damit können Sie den Befehl löschen.

# E-Mail-Empfang

Jedes Gerät kann zudem ein IMAP-Postfach überwachen. Sobald eine neue E-Mail eintrifft, werden die Info-Befehle des Geräts aktualisiert und können ein Szenario auslösen.

Die Konfiguration erfolgt auf der Registerkarte **Empfang** des Geräts:

-   **Empfang aktivieren**: Aktiviert die Überwachung des E-Mail-Postfachs
-   **IMAP-Server**, **IMAP-Sicherheit** und **IMAP-Port**: Einstellungen für die Verbindung zum Server (993 über SSL/TLS, 143 über STARTTLS oder ohne Verschlüsselung)
-   **IMAP-Benutzername** und **IMAP-Passwort**: Anmeldedaten des Kontos (das Passwort ist in der Datenbank verschlüsselt). Bei der OAuth2-Authentifizierung werden sie ausgeblendet.
-   **SSL-Zertifikat nicht überprüfen**: Nur für einen lokalen Server mit einem selbstsignierten Zertifikat verwenden
-   **Überwachter Ordner**: Zu überwachender IMAP-Ordner, `INBOX` standardmäßig
-   **Als gelesen markieren**: Markiert bearbeitete E-Mails auf dem Server als gelesen. Ohne diese Option wird der Posteingang nicht geändert.
-   **Absender**: Verarbeitet nur E-Mails, deren Absenderadresse einen der angegebenen Werte (durch Kommas getrennt) enthält, zum Beispiel `alarme@exemple.com, @mondomaine.fr`
-   **Betreff enthält**: Behandelt nur E-Mails, deren Betreff diesen Text enthält
-   **Anhänge speichern**: Speichert die Anhänge auf Jeedom. Sie werden automatisch nach der unter **Aufbewahrungsdauer** angegebenen Anzahl von Tagen gelöscht (standardmäßig 7).

Der Empfang erfolgt über einen Daemon, der auf der Konfigurationsseite des Plugins angezeigt wird. Er wird nur gestartet, wenn bei mindestens einem Gerät der Empfang aktiviert ist. Er wird vom Server sofort benachrichtigt (IMAP IDLE); falls der Server dies nicht zulässt, wird das Postfach minütlich überprüft.

Beim ersten Start werden nur die E-Mails verarbeitet, die nach der Aktivierung eingegangen sind. Wird der Daemon angehalten und anschließend neu gestartet, werden die in der Zwischenzeit eingegangenen E-Mails beim Neustart verarbeitet.

Sobald der Empfang aktiviert und die Geräte gespeichert sind, werden die folgenden Info-Befehle erstellt:

-   **Eingangsdatum**
-   **Absender**: E-Mail-Adresse des Absenders
-   **Absendername**
-   **Empfänger**
-   **HTML**: HTML-Inhalt der E-Mail
-   **Text**: Textinhalt der E-Mail (wird aus dem HTML-Code berechnet, wenn die E-Mail keine Textversion enthält)
-   **Anhänge**: Pfade zu den gespeicherten Anhängen, durch Kommas getrennt. Diese können unverändert in der Option „Dateien“ eines Befehls zum Versenden einer E-Mail wiederverwendet werden.
-   **Thema**

Die Befehle werden in dieser Reihenfolge aktualisiert, wobei der Befehl **Betreff** zuletzt kommt. Um ein Szenario beim Empfang einer E-Mail auszulösen, verwenden Sie daher den Befehl **Betreff** als Auslöser: Alle anderen Informationen der E-Mail sind bereits auf dem neuesten Stand. Das Szenario wird auch dann ausgelöst, wenn zwei aufeinanderfolgende E-Mails denselben Betreff haben.

> **Wichtig**
>
> Microsoft (Outlook, Hotmail, Microsoft 365) erlaubt keine IMAP- oder SMTP-Verbindungen per Passwort mehr: Verwenden Sie die unten beschriebene OAuth2-Authentifizierung. Für Gmail können Sie OAuth2 oder ein Anwendungspasswort verwenden.

Einige Beispiele für IMAP-Server:

-   **Gmail**: imap.gmail.com, Port 993, SSL/TLS
-   **iCloud**: imap.mail.me.com, Port 993, SSL/TLS
-   **Yahoo.com**: imap.mail.yahoo.com, Port 993, SSL/TLS
-   **Orange**: imap.orange.fr, Port 993, SSL/TLS
-   **Kostenlos**: imap.free.fr, Port 993, SSL/TLS

# OAuth2-Authentifizierung (Google und Microsoft 365)

Im Feld **Authentifizierung** des Geräts können Sie zwischen einem Passwort und einer OAuth2-Anmeldung bei einem Google- oder Microsoft-Konto (Microsoft 365, Outlook.com, Hotmail) wählen. Die gewählte Authentifizierungsmethode wird sowohl für den Versand (SMTP) als auch für den Empfang (IMAP) verwendet. Bei OAuth2 wird kein Passwort in Jeedom gespeichert.

Wenn Sie Google oder Microsoft auswählen, werden die SMTP- und IMAP-Server sowie die Ports automatisch ausgefüllt, sofern diese Felder leer sind.

## Voraussetzung: Eine OAuth2-Anwendung registrieren

Google und Microsoft gestatten den Zugriff auf E-Mails nur über eine bei ihnen registrierte App. Die Anmeldedaten werden einmalig auf der Konfigurationsseite des Plugins eingegeben (Schaltfläche **Konfiguration** auf der Plugin-Seite); dieselbe App wird für alle Geräte verwendet.

### Google

1.  In der [Google Cloud-Konsole](https://console.cloud.google.com/), Projekt erstellen
2.  Konfigurieren Sie unter **API und Dienste → OAuth-Einwilligungsbildschirm** den Einwilligungsbildschirm (Typ „Extern“ für ein Gmail-Konto, „Intern“ für Google Workspace) und fügen Sie anschließend Ihre Adresse als Testnutzer hinzu
3.  Erstellen Sie unter **API und Dienste → Anmeldeinformationen** eine **OAuth-Kunden-ID** vom Typ **Desktop-Anwendung**
4.  Tragen Sie die **Kunden-ID** und den **Kundengeheimcode** in die Konfiguration des Plugins ein

> **Wichtig**
>
> Wählen Sie bei Google Workspace den Typ „Intern“ aus: Es ist keine Google-Authentifizierung erforderlich und die Verbindung läuft nicht ab. Wenn IMAP deaktiviert ist, muss der Administrator dies in der Verwaltungskonsole aktivieren (**Anwendungen → Google Workspace → Gmail → Zugriff für Endnutzer**).
>
> Solange sich die App bei Google im „Test“-Modus befindet, läuft die Verbindung nach 7 Tagen ab. Bei einem privaten Gmail-Konto müssen Sie die App im Einwilligungsbildschirm in den „Produktions“-Modus versetzen (Google zeigt beim Anmelden die Warnung „App nicht validiert“ an; klicken Sie einfach auf „Weiter“). Bei einer „internen“ Google Workspace-App ist dies nicht erforderlich.

### Microsoft

1.  In der [Microsoft Entra-Portal](https://entra.microsoft.com/), öffnen Sie **App-Einträge → Neuer Eintrag**
2.  Wählen Sie „Konten in einem Organisationsverzeichnis und persönliche Microsoft-Konten“ (oder nur Ihre Organisation) ohne Umleitungs-URI
3.  Aktivieren Sie unter **Authentifizierung** die Option **Öffentliche Client-Streams zulassen**
4.  Fügen Sie unter **API-Berechtigungen → Berechtigung hinzufügen → Von meiner Organisation verwendete APIs → Office 365 Exchange Online** die delegierten Berechtigungen **IMAP.AccessAsUser.All** und **SMTP.Send** hinzu.
5.  Tragen Sie die **Anwendungs-ID (Kunde)** in die Plugin-Konfiguration ein. Wenn die Anwendung nur Konten Ihrer Organisation akzeptiert, geben Sie auch die Mandanten-ID an (ansonsten lassen Sie das Feld leer `common`)

In Microsoft 365 muss der Administrator außerdem IMAP und „authentifiziertes SMTP“ für das betreffende E-Mail-Konto zulassen.

## Konto verbinden

Speichern Sie die Geräte, nachdem Sie Google oder Microsoft ausgewählt haben, und klicken Sie anschließend auf **Konto verbinden**:

-   **Google**: Es öffnet sich ein Google-Fenster, um den Zugriff zu autorisieren. Google leitet anschließend auf eine Seite weiter, die nicht angezeigt wird (Adresse `http://127.0.0.1:47823/...`): Das ist normal. Kopieren Sie die vollständige Adresse dieser Seite, fügen Sie sie in das von Jeedom angezeigte Feld ein und klicken Sie auf **Bestätigen**
-   **Microsoft**: Jeedom zeigt einen Code an. Geben Sie diesen auf der sich öffnenden Microsoft-Seite ein und melden Sie sich anschließend an; Jeedom erkennt automatisch, wann die Autorisierung abgeschlossen ist.

Das verbundene Konto wird anschließend neben der Schaltfläche angezeigt. Die Verbindung wird automatisch erneuert. Über die Schaltfläche **Trennen** werden die in Jeedom gespeicherten Zugriffe gelöscht.

Bei Problemen (App gelöscht, Zugriff über das Google- oder Microsoft-Konto widerrufen, Passwort des Kontos geändert…) wird der Fehler in den Protokollen angezeigt `mail` und `mail_daemon` : Klicken Sie erneut auf **Konto verbinden**.

# Verwendung

Dieses Plugin funktioniert wie ein Modul, d. h., sobald es gespeichert ist, erscheint es in der Liste der Aktionen oder Befehle. So lässt es sich beispielsweise ganz einfach bei der Erstellung von Szenarien verwenden.

In einem Szenario müssen nach der Auswahl einer Aktion der Titel und die Nachricht eingegeben werden.

![mail5](../images/mail5.jpg)

> **Wichtig**
>
> Bei der Passwort-Authentifizierung mit Gmail muss ein App-Passwort verwendet werden: Mein Konto ⇒ Sicherheit ⇒ Zwei-Faktor-Authentifizierung ⇒ App-Passwörter. Die OAuth2-Authentifizierung macht diesen Schritt überflüssig.

> **Tipp**
>
> Das HTML-Format wird vom Szenario-Editor für den Nachrichtentext unterstützt.

> **Tipp**
>
> Denken Sie daran, alle Änderungen zu speichern.
