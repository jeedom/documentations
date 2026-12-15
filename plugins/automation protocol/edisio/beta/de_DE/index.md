# Edisio

Plugin zur Nutzung des Edisio-Protokolls mit Jeedom

# Konfiguration

Das edisio-Plugin ermöglicht die Kommunikation mit allen Geräten, die mit dem edisio-USB-Modul kompatibel sind.

## Einrichtung des Plugins

Nachdem Sie das Plugin heruntergeladen haben, müssen Sie es lediglich aktivieren und den Port auf „auto“ setzen. Nach dem Speichern sollte der Daemon starten. Das Plugin ist bereits standardmäßig konfiguriert; Sie müssen also nichts weiter tun. Sie können diese Konfiguration jedoch ändern. Hier sind die Details (einige Einstellungen sind möglicherweise nur im Expertenmodus sichtbar):

![edisio1](../images/edisio1.JPG)

-   **Abhängigkeiten**: In diesem Bereich wird der Status der Abhängigkeiten angezeigt. Wenn diese nicht in Ordnung sind, können Sie sie entweder manuell starten oder 5 Minuten warten – Jeedom startet sie dann automatisch.
-   **Daemon**: In diesem Abschnitt wird der Status des Daemons angezeigt (sowohl lokal als auch remote). Sollte der Status nicht „OK“ sein, können Sie den Daemon entweder manuell starten oder 5 Minuten warten – Jeedom startet ihn dann automatisch.
-   **Konfiguration**: In diesem Bereich können Sie die allgemeinen Einstellungen des Plugins konfigurieren.
    -   *Folgende IDs sperren*: Hiermit können Sie Jeedom eine Liste von Edisio-IDs bereitstellen, damit Jeedom die entsprechenden Geräte nicht anlegt. Die IDs müssen durch Leerzeichen voneinander getrennt sein. Beispiel: „1356AD87 DB54AF“.
-   **Lokaler Daemon**: Lokale (oder, je nach Bezeichnung, entfernte) Konfigurationseinstellungen des Daemons.
    -   *edisio-Anschluss*: Der USB-Anschluss, an den Ihre edisio-Schnittstelle angeschlossen ist.
        > **Tipp**
>
        > Wenn Sie nicht wissen, welcher USB-Anschluss verwendet wird, können Sie einfach „Auto“ angeben.
    -   *Interner Socket-Port (gefährliche Änderung, muss auf allen entfernten Jeedom-Edisio-Geräten denselben Wert haben)*: Ermöglicht die Änderung des internen Kommunikationsports des Daemons.

> **Wichtig**
>
> Nur ändern, wenn Sie wissen, was Sie tun.

Um den Daemon im Debug-Modus zu starten, müssen Sie lediglich in der Log-Konfiguration des Plugins den Debug-Modus aktivieren, die Einstellungen speichern und den Daemon neu starten.

> **Wichtig**
>
> In diesem Modus gibt der Daemon viele Meldungen aus. Sobald das Debugging abgeschlossen ist, darf man nicht vergessen, auf „Neustart“ zu klicken, um den Debug-Modus zu verlassen!!

## Konfiguration der Geräte

Die Konfiguration der edisio-Geräte ist über das Plugin-Menü zugänglich:

![edisio10](../images/edisio10.JPG)

So sieht die Seite des Edisio-Plugins aus (hier bereits mit 4 Geräten):

![edisio2](../images/edisio2.JPG)

> **Tipp**
>
> Wie an vielen Stellen bei Jeedom erscheint ein Schnellzugriffsmenü, wenn Sie den Mauszeiger ganz nach links bewegen (Sie können es in Ihren Einstellungen so einstellen, dass es immer sichtbar bleibt).

Hier finden Sie:

-   Eine Schaltfläche zum manuellen Anlegen eines Geräts
-   eine Taste zum Umschalten auf „Ein“
-   Eine Schaltfläche zum Anzeigen der Plugin-Konfiguration
-   Eine Schaltfläche, die Ihnen den Betriebsstatus aller Ihrer Edisio-Geräte anzeigt
-   Und darunter finden Sie die Liste Ihrer Geräte

Sobald Sie auf einen davon klicken, erhalten Sie:

![edisio3](../images/edisio3.JPG)

Hier finden Sie alle Einstellungen für Ihre Geräte:

-   Name des edisio-Geräts: Name Ihres edisio-Geräts
-   ID: Die ID Ihres Sensors (nur mit Bedacht ändern)
-   Aktivieren: Damit können Sie Ihre Geräte aktivieren
-   Sichtbar: Macht es auf dem Dashboard sichtbar
-   Übergeordnetes Objekt: Gibt das übergeordnete Objekt an, zu dem das Gerät gehört
-   Kategorie: Die Kategorien des Geräts (es kann mehreren Kategorien angehören)
-   Batterie nicht überprüfen: Weist Jeedom an, Sie nicht zu benachrichtigen, wenn das Gerät einen „Batterie schwach“-Datensatz sendet (einige Module verarbeiten diese Information nicht korrekt und lösen Fehlalarme aus)
-   Maximal zulässige Verzögerung zwischen zwei Nachrichten (Min.): Die maximal zulässige Verzögerung zwischen zwei Nachrichten, bevor Jeedom das Gerät als „Timeout“ meldet. Achtung: Für diesen Parameter muss die Option „Wiederholung der Nachrichten alle (Min.) erzwingen“ konfiguriert sein, und der Wert muss größer als dieser sein.
-   Kommentar: Hier können Sie Kommentare zu den Geräten hinterlassen (z. B.: Batterie am XX.XX.XXXX gewechselt)
-   Gerät: Hier können Sie das Modell Ihres Geräts festlegen (dies muss nur bei der manuellen Erstellung eines Geräts konfiguriert werden; bei der automatischen Erstellung füllt Jeedom dieses Feld selbstständig aus)
-   Erstellungsdatum: Zeigt das Erstellungsdatum des Geräts an
-   Kommunikation: Zeigt das Datum der letzten Kommunikation mit dem Gerät an (kann beispielsweise bei einer Steckdose leer sein)
-   Batterie: Akkustand des Geräts
-   Status: Status des Geräts (kann beispielsweise „Timeout“ sein)

Nachfolgend finden Sie eine Liste der Befehle:

-   Der auf dem Dashboard angezeigte Name
-   Typ und Untertyp
-   den Schlüssel der Information, wenn es sich um eine Information handelt, oder den zu sendenden Hexadezimalcode, wenn es sich um eine Aktion handelt. Über die Konfigurationen lassen sich diese Felder automatisch ausfüllen (dazu muss das Gerät angelegt, die Konfiguration ausgewählt und anschließend gespeichert werden)
-   „Wert der Statusrückmeldung“ und „Dauer bis zur Statusrückmeldung“: Damit kann Jeedom mitgeteilt werden, dass der Wert nach einer Änderung der Information Y bzw. X Minuten nach der Änderung wieder auf den ursprünglichen Wert zurückgesetzt werden soll. Beispiel: Bei einem Präsenzmelder, der nur bei Erkennung einer Präsenz ein Signal sendet, ist es sinnvoll, beispielsweise den Wert auf 0 und die Dauer auf 4 zu setzen, damit Jeedom 4 Minuten nach einer Bewegungserkennung (und sofern seitdem keine neue Erkennung stattgefunden hat) den Wert der Information wieder auf 0 zurücksetzt (keine Bewegung mehr erkannt).
-   Protokollieren: Ermöglicht die Protokollierung der Daten
-   Anzeigen: Ermöglicht die Anzeige der Daten auf dem Dashboard
-   Ereignis: Im Fall von Edisio muss dieses Kästchen immer angekreuzt sein, da ein Edisio-Modul nicht abgefragt werden kann
-   Einheit: Dateneinheit (kann leer sein)
-   min/max: Datengrenzen (können leer sein)
-   Erweiterte Konfiguration (kleine Zahnräder): Ermöglicht die Anzeige der erweiterten Konfiguration der Steuerung (Protokollierungsmethode, Widget…​)
-   Testen: Ermöglicht das Testen des Befehls
-   Löschen (Minuszeichen): Zum Löschen des Befehls

## Arbeiten an den edisio-Geräten

Oben auf Ihrer Konfigurationsseite für das Gerät befinden sich drei Schaltflächen, mit denen Sie bestimmte Optionen einstellen können:

-   Duplizieren: Ermöglicht das Duplizieren des Geräts
-   Konfigurieren (kleine Zahnräder): Das Prinzip ist dasselbe wie bei den Steuerelementen; dies ermöglicht eine erweiterte Konfiguration der Geräte

## Einbindung eines edisio-Geräts

Das Hinzufügen eines Edisio-Geräts ist ganz einfach: Sie müssen lediglich in den Einbindungsmodus wechseln und warten, bis das Gerät eine Nachricht sendet. Sobald dies geschehen ist, meldet Jeedom, dass ein neues Gerät eingebunden wurde, und legt automatisch einen Eintrag dafür an.

# Liste der kompatiblen Module

Hier finden Sie eine Liste der kompatiblen Module [hier](https://doc.jeedom.com/de_DE/edisio/equipement.compatible)
