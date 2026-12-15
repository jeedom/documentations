# EcoRT2-Plugin

Mit diesem Plugin lässt sich ein IPX 800 v4 verwalten.

# Einrichtung des Plugins

Nachdem Sie das Plugin heruntergeladen haben, müssen Sie es lediglich aktivieren – es sind keine weiteren Einstellungen erforderlich.

> **HINWEIS**
>
> Auf dieser Seite können Sie den Status des Daemons einsehen, der den ecoRT2 überwacht.

# Konfiguration der Geräte

Die Konfiguration der ecoRT2-Geräte erfolgt über das Plugin-Menü und anschließend über das Hausautomationsprotokoll:

Hier finden Sie alle Einstellungen für Ihre Geräte:

-   **Name des ecoRT2-Geräts**: Name Ihres ecoRT2-Geräts.
-   **Übergeordnetes Objekt**: Gibt das übergeordnete Objekt an, zu dem das Gerät gehört.
-   **Aktivieren**: Damit können Sie Ihre Geräte aktivieren.
-   **Sichtbar**: Macht Ihre Geräte auf dem Dashboard sichtbar.
-   **Kategorie**: Die Kategorien des Geräts (es kann mehreren Kategorien angehören).
-   **IP**: Die IP-Adresse des ecoRT2.
-   **API-Schlüssel**: API-Schlüssel von ecoRT2 (standardmäßig lautet der API-Schlüssel „apikey“).
-   **Erweiterung**: Hier müssen die auf dem ecoRT2 vorhandenen Erweiterungen angegeben werden, damit Jeedom sie abfragen kann. Beispiel: Für enOcean muss „ENO“ eingegeben werden (wenn Sie mehrere haben, müssen Sie diese durch Kommas trennen (``,``)). Normalerweise werden alle Erweiterungen unterstützt. Informationen zum einzufügenden Code der jeweiligen Erweiterung finden Sie in der entsprechenden Dokumentation.

Das Standard-Plugin erstellt nichts. Sie müssen dies entsprechend Ihrer Konfiguration selbst vornehmen, werden dabei jedoch angeleitet.

# Steuerungen

## Aktion

Es gibt folgende Aktionsarten:

-   **Ein**: Dient dazu, einen Ausgang (oder einen virtuellen Eingang) auf 1 zu setzen oder einem analogen Eingang (oder Zähler) einen Wert zuzuweisen.
-   **Aus**: Dient dazu, einen Ausgang (oder einen virtuellen Eingang) auf 0 zu setzen.
-   **Umschalten**: Ermöglicht es, den Zustand eines Ausgangs (oder eines virtuellen Eingangs) umzukehren.

Es gibt folgende Arten von Aktoren:

-   **Relais**
-   **Virtueller Ausflug**
-   **Zähler**
-   **Steuerleitung**

> **HINWEIS**
>
> Bestimmte Arten von Aktoren können je nach Art der Aktion ausgeblendet werden.

Je nach Art der Aktion und des Aktors stehen Ihnen dann verschiedene Parameter zur Verfügung, darunter:

-   Relaisnummer
-   Nummer des virtuellen Ausgangs
-   Zählerstand und Vorgang (z. B. +200 oder -100)
-   Nummer des Steuerdrahts sowie Wert des Befehls (0 Komfort, 1 Eco, 2 Frostschutz, 3 Aus, 4 Komfort-1, 5 Komfort-2)

## Info

Es gibt verschiedene Arten:

-   Schnellansicht des Arbeitsplatzes
-   Relais
-   Virtueller Ausgang
-   Digitaler Eingang
-   Zähler
-   EnOcean
-   Zählerstand
-   Tore-Index
-   Verbrauchsindex
-   Verteilungsindex
-   Ferninformationsindex
-   Positionsindex
-   Index/Tag der Eintragung
-   Gesamtpreis nach Zählerstand
-   Gesamtpreis des Tores
-   Gesamtpreis für den Stromverbrauch
-   Gesamtpreis bei „Tore Distribution“
-   Kumulierte Preise für Telekommunikations- und Informationsdienste
-   Gesamtpreis pro Position
-   Gesamtpreis/Tag pro Position
-   Steuerleitung

Für jeden Typ fragt Jeedom nach der Nummer der gewünschten Information.
