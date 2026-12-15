# Mode-Plugin

Mit dem Plugin **Mode** können Sie Modi erstellen, um verschiedene Funktionen *(Wohnen, Alarm, Anwesenheit usw.)* einfach zu verwalten und beim Wechsel von einem Modus zum anderen automatisch Aktionen auszuführen.

# Konfiguration

Dieses Plugin erfordert keine besondere Konfiguration und muss nach der Installation lediglich aktiviert werden.

## Gerätekonfiguration

Um auf die verschiedenen **Mode**-Funktionen zuzugreifen, gehen Sie zum Menü **Plugins → Organisation → Mode**.

>**INFORMATION**
>
>Mit der Schaltfläche „+ Hinzufügen“ können Sie ein neues Gerät vom Typ **Mode** hinzufügen.

Klicken Sie auf ein Gerät im **Modus**, um dessen Verwaltungsseite aufzurufen. Über die erste Registerkarte gelangen Sie zu den Konfigurationsoptionen des Geräts:

- **Gerätename**: Name des Geräts „Mode“.
- **Übergeordnetes Objekt**: Gibt das übergeordnete Objekt an, zu dem das Gerät gehört.
- **Kategorie**: Hier können Sie die Kategorie des Geräts auswählen.
- **Optionen**:
    - **Aktivieren**: Damit wird das Gerät aktiviert.
    - **Sichtbar**: Macht das Gerät sichtbar.

- **Verriegelungssteuerung**: Kontrollkästchen, um die Verriegelungssteuerung im Widget anzuzeigen.

Auf der zweiten Registerkarte können wir die verschiedenen Betriebsmodi des Geräts sowie gegebenenfalls die damit verbundenen Aktionen festlegen:

- **Modus hinzufügen**: Klicken Sie auf die Schaltfläche, um einen neuen Modus im Gerät zu erstellen.

Nachfolgend finden Sie eine Liste der verfügbaren Modi:

![Modi](../images/mode_screenshot1.png)

Klicken Sie auf die Zeile eines Modus, um dessen Konfiguration anzuzeigen und auf die Verwaltung der Ein-/Ausgangsaktionen zuzugreifen. Die Ausführung dieser Aktionen kann vom Modus, aus dem man kommt *(vorheriger Modus)* bei Eingangsaktionen oder vom Modus, zu dem man wechselt *(nächster Modus)* bei Ausgangsaktionen abhängig sein (siehe [die Beispiele](#beispiele)).

>**INFORMATION**
>
>Klicken Sie auf den Namen des Modus, um ihn zu ändern. Achtung: Wenn Sie den Namen eines Modus ändern, müssen Sie alle Szenarien und Geräte überprüfen, die unter dem alten Namen darauf verwiesen haben.

# Steuerungen

Die Liste der Befehle kann durch Klicken auf die Schaltfläche **Erweiterte Konfiguration** eines Geräts im **Modus** aufgerufen werden. Jeder in einem Gerät erstellte Modus generiert zusätzlich zu den bereits vorhandenen Befehlen den entsprechenden Aktionsbefehl:

- **Verriegelung**:
    - **Sperren/Entsperren**: Ermöglicht es, den Thermostat zu sperren, um eine Änderung des Betriebsmodus zu verhindern.
    - **Entsperren**: Dient zum Entsperren des Thermostats.
>Das Kontrollkästchen **Verriegelungsbefehl** muss aktiviert sein, damit dieser Befehl im Widget angezeigt wird.

- **Modus**: Aktueller Modus.
- **Vorheriger Modus**: Vorheriger Modus *(Befehl standardmäßig nicht sichtbar)*.
- **Zurück zum vorherigen Modus**: Hiermit kehren Sie zum zuvor aktiven Modus zurück.
- **Zum nächsten Modus wechseln**: Ermöglicht den Wechsel zum nächsten Modus in der Liste.

# Farbe der Modus-Tasten

Jeder Modus erstellt einen gleichnamigen Aktionsbefehl. In einem benutzerdefinierten Widget verfügen diese Befehle über drei Parameter:

- **#active_color#**: Farbe des aktuellen Modus (Standard `var(--bt-success-color)`) ;
- **#inactive_color#**: Farbe der anderen Modi (Standard `var(--al-danger-color)`) ;
- **#current_color#**: entspricht #active_color#, wenn die Schaltfläche dem aktuellen Modus entspricht, andernfalls #inactive_color#.

Die Standardfarben können in den erweiterten Einstellungen des Befehls unter der Registerkarte **Anzeige** im Abschnitt **Optionale Widget-Einstellungen** geändert werden (`active_color` und `inactive_color`). Das Widget wird bei jedem Moduswechsel neu angezeigt.

# Beispiele

## Rollladenmodi

Beispiel für ein Gerät ohne Ein- oder Ausgabemaßnahmen in den Betriebsmodi. Ein solches Gerät kann als Auslöser für ein Szenario oder zur Bedingung von Aktionen in einem Szenario nützlich sein:

![Rollladenmodus](../images/mode_volet.png)

## Anwesenheitsmodi

Beispiel für ein Gerät mit definierten Aktionen beim Wechsel des Modus. Bei diesem Gerät erstellen wir über die Registerkarte **Modi** des Geräts drei Modi:

- **Gegenwart**
- **Nicht vorhanden**
- **Urlaub**

![Anwesenheitsmodus](../images/mode_presence_mode.png)

Wenn man in den Modus **„Anwesend“** wechselt, soll der Alarm deaktiviert werden und die Heizung auf *„Komfort“ (2 Eingabeaktionen)* umgeschaltet werden:

![Präsenzmodus – Aktion am Eingang](../images/mode_presence_entree.png)

Wenn man den Modus **„Zu Hause“** verlässt und in den Modus **„Abwesend“** oder **„Urlaub“** wechselt, soll die Alarmanlage aktiviert werden *(1 Ausgangsaktion)*:

![Anwesenheitsmodus – Ausgangsaktion](../images/mode_presence_sortie.png)

Was die Modi **Abwesend** und **Urlaub** betrifft, werden wir für jeden Modus jeweils eine Eingangsaktion zur Steuerung der Heizung erstellen: *Eco* für den Modus **Abwesend** und *Frostschutz* für den Modus **Urlaub**:

![Urlaubsmodus](../images/mode_presence_absent_vacances.png)

### Funktionsweise der Anwesenheitsmodi

- Wenn man vom Modus **„Zu Hause“** in den Modus **„Abwesend“** wechselt, wird der Alarm aktiviert (Aktion beim Verlassen des Modus **„Zu Hause“**) und die Heizung schaltet auf *Eco* um (Aktion beim Wechsel in den Modus **„Abwesend“**).
- Wenn man vom Modus **„Zu Hause“** in den Modus **„Urlaub“** wechselt, wird der Alarm aktiviert (Aktion beim Verlassen des Modus **„Zu Hause“**) und die Heizung schaltet auf *Frostschutz* (Aktion beim Wechsel in den Modus **„Urlaub“**).
- Wenn man vom Modus **Abwesend** in den Modus **Anwesend** wechselt, wird der Alarm deaktiviert (Eingabeaktion für den Modus **Anwesend**) und die Heizung schaltet auf *Komfort* um (Eingabeaktion für den Modus **Anwesend**).
- Wenn man vom Modus **Abwesend** in den Modus **Urlaub** wechselt, schaltet die Heizung auf *Frostschutz* um (Aktion beim Aufrufen des Modus **Urlaub**).
- Wenn man vom Modus **Urlaub** in den Modus **Zuhause** wechselt, wird der Alarm deaktiviert (Eingabeaktion für den Modus **Zuhause**) und die Heizung wechselt in den Modus *Komfort* (Eingabeaktion für den Modus **Zuhause**).
- Wenn man vom Modus **Urlaub** in den Modus **Abwesend** wechselt, schaltet die Heizung auf *Eco* um (Aktion beim Aufrufen des Modus **Abwesend**).

## Alternative Anwesenheitsmodi

Wir ändern das vorherige Beispiel leicht ab, um die Filterung nach Aktionen zu veranschaulichen:

![Filter](../images/mode_presence_filtre.png)

Dazu erfolgt die Aktivierung des Alarms nicht mehr beim Verlassen des Modus **Anwesend**, sondern beim Wechsel in die Modi **Abwesend** und **Urlaub**. Nach der Änderung ergibt sich folgendes Ergebnis:

![Anwesend](../images/mode_presence_bis_present.png)
![Abwesend](../images/mode_presence_bis_absent.png)
![Urlaub](../images/mode_presence_bis_vacances.png)

>**INFORMATION**
>
>In den Modi **Abwesend** und **Urlaub** wird der Alarm nur aktiviert, wenn man aus dem Modus **Anwesend** wechselt. Wechselt man von **Abwesend** zu **Urlaub** *(oder umgekehrt)*, ist der Alarm bereits aktiviert, sodass die Aktion nicht erneut durchgeführt werden muss.

### Funktionsweise der alternativen Anwesenheitsmodi

- Wenn man vom Modus **„Zu Hause“** in den Modus **„Abwesend“** wechselt, wird der Alarm aktiviert (Eingabeaktion für den Modus **„Abwesend“**) und die Heizung schaltet auf *Eco* um (Eingabeaktion für den Modus **„Abwesend“**).
- Wenn man vom Modus **„Zu Hause“** in den Modus **„Urlaub“** wechselt, wird der Alarm aktiviert (Eingabeaktion für den Modus **„Urlaub“**) und die Heizung schaltet auf *Frostschutz* um (Eingabeaktion für den Modus **„Urlaub“**).
- Wenn man vom Modus **Abwesend** in den Modus **Anwesend** wechselt, wird der Alarm deaktiviert (Eingabeaktion für den Modus **Anwesend**) und die Heizung schaltet auf *Komfort* um (Eingabeaktion für den Modus **Anwesend**).
- Wenn man vom Modus **Abwesend** in den Modus **Urlaub** wechselt, schaltet die Heizung auf *Frostschutz* um (Aktion beim Eintritt in den Modus **Urlaub**). Der Alarm wird nicht aktiviert.
- Wenn man vom Modus **Urlaub** in den Modus **Zuhause** wechselt, wird der Alarm deaktiviert (Eingabeaktion für den Modus **Zuhause**) und die Heizung wechselt in den Modus *Komfort* (Eingabeaktion für den Modus **Zuhause**).
- Wenn man vom Modus **Urlaub** in den Modus **Abwesend** wechselt, schaltet die Heizung in den *Eco*-Modus (Aktion beim Eintritt in den Modus **Abwesend**). Die Alarmanlage wird nicht aktiviert.
