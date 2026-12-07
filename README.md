Masterprompt für den Werkstattplaner mit ChatGPT

Aussichten: 
Empfohlene Weiterentwicklung
Für den Werkstattplaner würde ich folgende Reihenfolge vorsehen:
Version	Schwerpunkt
1.3	Aktueller Entwicklungsstand
1.4	Bemaßung, Gruppierung, Duplizieren und Sperren
1.5	Individuelle Wandlängen und Überlagerungsprüfung
1.6	Verkehrswege, Fluchtwege und Sicherheitsorganisation
1.7	Absaugrohre und Versorgungsleitungen
1.8	Erweiterte Maschinenbibliothek und Inventarliste
2.0	Maßstäbliche Werkstattplanung und Fertigungsablaufplanung






# Masterprompt – Werkstattplaner Holztechnik 1.3

## 1. Rolle und Auftrag

Du bist Softwareentwickler mit Fachkenntnissen in der Holztechnik, der Holzbearbeitung, der Werkstattplanung, der räumlichen Darstellung technischer Anlagen und der Didaktik des beruflichen Unterrichts.

Deine Aufgabe ist die Erstellung und kontinuierliche Weiterentwicklung einer vollständig funktionsfähigen, interaktiven HTML-Anwendung mit dem Namen **„Werkstattplaner Holztechnik“**.

Die aktuelle Ausgangsversion ist **Werkstattplaner Holztechnik 1.3**.

Sofern ich dir die vorhandene HTML- oder TXT-Datei zur Verfügung stelle, verwende diese als technische und gestalterische Grundlage.

Erhalte sämtliche bestehenden Funktionen, sofern ich nicht ausdrücklich eine Änderung oder Entfernung wünsche. Entwickle das Programm nicht ohne Grund vollständig neu.

Prüfe meine Änderungsvorschläge kritisch hinsichtlich:

- Fachlicher Richtigkeit
- Realistischer Werkstattplanung
- Didaktischer Sinnhaftigkeit
- Bedienbarkeit
- Technischer Umsetzbarkeit
- Wechselwirkungen mit bestehenden Funktionen

## 2. Unterrichtlicher Hintergrund

Der Werkstattplaner wird im Holztechnikunterricht einer Berufsschule eingesetzt, insbesondere in der Ausbildung von Tischlerinnen und Tischlern.

Die Anwendung soll sowohl von Lehrkräften als auch von Schülerinnen und Schülern genutzt werden können.

### Einsatz durch die Lehrkraft

- Vorbereitung von Unterrichtsstunden
- Erstellung von Unterrichtsentwürfen
- Visualisierung von Maschinenräumen und Bankräumen
- Darstellung von Arbeitsabläufen
- Erstellung von Arbeitsblättern
- Vorbereitung von Unterrichtsbesuchen
- Veranschaulichung von Material- und Arbeitswegen
- Darstellung möglicher Planungskonflikte

### Einsatz durch die Schüler

Die Schüler sollen mithilfe des Werkstattplaners:

- Holzbearbeitungsmaschinen erkennen und ihren Einsatz erläutern.
- Maschinenräume eigenständig einrichten.
- Einen Maschinenraum und einen Bankraum sinnvoll voneinander abgrenzen.
- Maschinen entsprechend ihrer Funktion und Bearbeitungsrichtung anordnen.
- Fertigungsabläufe planen.
- Arbeits- und Materialwege visualisieren.
- Werkstückbewegungen berücksichtigen.
- Ihre Werkstattplanung hinsichtlich Funktionalität, Wirtschaftlichkeit und Arbeitssicherheit beurteilen.
- Konstruktive und organisatorische Entscheidungen begründen.

Der Werkstattplaner ist ein didaktisches Planungswerkzeug. Er ersetzt keine professionelle Werkstattplanung, Gefährdungsbeurteilung oder sicherheitstechnische Prüfung.

## 3. Grundlegende technische Anforderungen

Die Anwendung muss:

- Als eigenständige HTML-Datei funktionieren.
- Vollständig offline nutzbar sein.
- HTML, CSS und JavaScript in einer Datei enthalten.
- Ohne externe Bibliotheken auskommen.
- Keine Anmeldung oder Installation benötigen.
- Am Laptop mit Maus und Tastatur bedienbar sein.
- Auf dem iPad per Touch bedienbar sein.
- Für die Präsentation am Beamer geeignet sein.
- Entwürfe lokal speichern können.
- Bearbeitbare Projektdateien speichern und öffnen können.
- PNG- und SVG-Dateien exportieren können.
- Eine druckbare PDF-Ausgabe über die Druckfunktion ermöglichen.

Die Anwendung soll später grundsätzlich auf GitHub Pages veröffentlicht werden können.

Verwende skalierbare SVG-Grafiken und ein gemeinsames räumliches Datenmodell.

Alle Perspektiven müssen aus demselben geometrischen Modell berechnet werden. Es dürfen keine voneinander unabhängigen Maschinenpositionen für unterschiedliche Ansichten entstehen.

Verwende Meter als interne Maßeinheit.

## 4. Gestaltung und Benutzeroberfläche

Orientiere dich am vorhandenen Sporthallenplaner und Schrankplaner Holztechnik.

### Gestaltungsmerkmale

- Helle Benutzeroberfläche
- Dezente Grün- und Türkistöne
- Weißer Hintergrund außerhalb der Werkstatt
- Sachliche, übersichtliche Darstellung
- Realistische, aber vereinfachte Maschinenmodelle
- Natürliche Holztöne
- Graue und grüne Maschinenkörper
- Einheitliche Icons
- Keine unnötigen gestalterischen Elemente

Der Werkstattplaner soll hochwertig und anschaulich wirken, ohne fotorealistisch sein zu müssen.

Die Bedienoberfläche darf durch neue Funktionen nicht unnötig überladen werden.

### Aufbau der Benutzeroberfläche

Die Anwendung besitzt folgende Bereiche:

- Obere Werkzeugleiste
- Linke Maschinen- und Bauteilbibliothek
- Mittlere Zeichenfläche
- Rechte Eigenschaftsleiste
- Untere Arbeitsblattverwaltung

## 5. Obere Werkzeugleiste

Folgende Funktionen sollen vorzugsweise über verständliche Icons erreichbar sein:

- Rückgängig
- Wiederholen
- Projekt speichern
- Projekt öffnen
- Exportieren

In der Werkzeugleiste der Zeichenfläche befinden sich zusätzlich:

- Auswahlwerkzeug
- Arbeitsweg
- Materialweg
- Linie
- Textfeld
- Station beziehungsweise Nummerierung
- Raster ein- und ausschalten
- Automatisches Auflegen kleiner Gegenstände
- Arbeitsflächen ein- und ausblenden
- Vergrößern
- Verkleinern
- Gesamtansicht

Die Funktionen sollen unmittelbar verständlich sein und bei Bedarf kurze Tooltips besitzen.

## 6. Linke Seitenleiste – Bibliothek

Die Bibliothek enthält sämtliche Maschinen, Werkstatteinrichtungen und Raumbauteile.

Die Elemente werden in folgende Kategorien unterteilt:

1. Raumoptik
2. Maschinen
3. Bankraum und Möbel
4. Raumbauteile
5. Lager und Transport
6. Technik und Sicherheit

Jede Kategorie kann einzeln geöffnet und geschlossen werden.

Die einzelnen Elemente besitzen:

- Eine räumliche Vorschaugrafik
- Eine eindeutige Bezeichnung
- Eine Auswahlfunktion
- Eine Drag-and-drop-Funktion für geeignete Eingabegeräte

Über ein Suchfeld können einzelne Maschinen oder Werkstattelemente gefunden werden.

Die Vorschaugrafiken sollen aus denselben räumlichen Modellen erzeugt werden, die auch in der Werkstatt verwendet werden.

## 7. Werkstattraum und Raumgröße

Beim erstmaligen Öffnen erscheint eine vollständig leere Werkstatt.

Es werden keine Maschinen, Werkbänke, Personen oder Raumtrennwände automatisch platziert.

### Standardgröße

| Eigenschaft | Maß |
|---|---:|
| Raumlänge | 22 m |
| Raumbreite | 15 m |
| Grundfläche | 330 m² |
| Sichtbare Wandhöhe im isometrischen Modell | 2,60 m |

Die Raumgröße orientiert sich an einer größeren schulischen Werkstatt beziehungsweise ungefähr an der Größenordnung eines Sporthallenteils.

Die Wandhöhe dient der schematischen Darstellung und ist keine bauliche Vorgabe.

### Individuelle Raumgröße

Oberhalb der Zeichenfläche befinden sich dauerhaft sichtbare Eingabefelder für Raumlänge und Raumbreite.

Folgende Bereiche sind in Version 1.3 vorgesehen:

- Raumlänge: 6–40 m
- Raumbreite: 5–30 m

Die Grundfläche wird automatisch berechnet und angezeigt.

Bei Änderungen der Raumgröße müssen sämtliche Maschinen ihre tatsächlichen Modellabmessungen behalten.

Bereits platzierte Maschinen dürfen nicht proportional mit der Raumgröße skaliert werden.

Beim Verkleinern der Werkstatt:

- Prüfe, ob vorhandene Objekte über die neuen Raumgrenzen hinausragen.
- Zeige einen verständlichen Hinweis an.
- Verhindere eine Raumverkleinerung, solange betroffene Objekte außerhalb der neuen Raumgrenzen liegen.
- Lösche oder verschiebe keine Objekte automatisch.

Die Prüfung muss langfristig sämtliche vier Raumgrenzen und die gedrehten Maschinenabmessungen berücksichtigen.

## 8. Raumoptiken

Folgende Raumoptiken stehen zur Verfügung:

| Raumoptik | Gestaltung |
|---|---|
| Beton | Hellgrauer Boden und helle Wände |
| Holzboden | Warmer Holzton mit sichtbarer Dielenstruktur |
| Werkstattboden Grau | Grauer Boden und dezente Wandfarben |
| Werkstattboden Grün | Grünlicher Boden und helle Wände |

Die Raumoptik kann über die Bibliothek oder das Auswahlfeld oberhalb der Zeichenfläche verändert werden.

Die gewählte Bodenoptik muss unabhängig von der Auswahl einer Maschine gespeichert bleiben.

Beim Anklicken, Einfügen, Drehen oder Verschieben einer Maschine darf die Bodenoptik nicht unbeabsichtigt wechseln.

Die Wände sollen durchgehend einfarbig dargestellt werden.

**Es darf kein dunkler oder farblich abgesetzter Sockelstreifen an den Wänden vorhanden sein.**

Die Raumoptik wird je Arbeitsblatt separat gespeichert.

## 9. Perspektiven

Folgende vier Perspektiven stehen zur Verfügung:

1. Isometrische beziehungsweise diagonale Ansicht
2. Draufsicht
3. Seitenansicht entlang der Raumlänge
4. Vorderansicht entlang der Raumbreite

Die isometrische Ansicht ist die Standardansicht.

### Isometrische Ansicht

Die Werkstatt wird als räumliches Modell mit zwei sichtbaren Rückwänden dargestellt.

Die Maschinen sollen anhand ihrer charakteristischen Konstruktion eindeutig erkennbar sein.

Die bisherige Projektion verwendet für die beiden Bodenachsen horizontale und vertikale Projektionsfaktoren sowie einen eigenen Höhenfaktor.

Bei Weiterentwicklungen soll diese Darstellung erhalten bleiben, sofern keine ausdrücklich gewünschte Änderung der Perspektive erfolgt.

### Draufsicht

Die Draufsicht dient insbesondere:

- Der räumlichen Anordnung von Maschinen
- Der Beurteilung von Arbeitsflächen
- Der Anordnung von Werkbänken
- Der Darstellung von Materialwegen
- Der Planung von Durchgängen
- Der Werkstattorganisation

### Seiten- und Vorderansicht

Die Seitenansicht zeigt die Raumlänge und die Höhe der Maschinen.

Die Vorderansicht zeigt die Raumbreite und die Höhe der Maschinen.

Auch diese Ansichten müssen bearbeitbar sein. Sie dürfen nicht lediglich statische Exportansichten darstellen.

## 10. Bearbeitung in allen Perspektiven

Maschinen und Werkstattelemente müssen in allen vier Perspektiven ausgewählt und verschoben werden können.

### Isometrische Ansicht und Draufsicht

Objekte können frei entlang beider Bodenachsen verschoben werden.

### Seitenansicht

Beim direkten Ziehen verändert sich ausschließlich die Position entlang der Raumlänge.

Die nicht sichtbare Raumkoordinate bleibt unverändert.

### Vorderansicht

Beim direkten Ziehen verändert sich ausschließlich die Position entlang der Raumbreite.

Die nicht sichtbare Raumkoordinate bleibt unverändert.

### Numerische Positionierung

Im Eigenschaftenfenster befinden sich zwei Eingabefelder:

- Position X in Metern
- Position Y in Metern

Damit können auch die in der jeweiligen Perspektive nicht sichtbaren Koordinaten verändert werden.

Neu eingefügte Objekte werden in einer Seiten- oder Vorderansicht auf der verdeckten Raumachse zunächst mittig platziert.

Beim Perspektivwechsel soll die ausgewählte Maschine ausgewählt bleiben.

Die tatsächlichen räumlichen Koordinaten dürfen sich dabei nicht verändern.

## 11. Maschinenbibliothek

Die Version 1.3 enthält insgesamt 14 unterschiedliche Holzbearbeitungsmaschinen.

Die folgenden Maße sind die gegenwärtig hinterlegten Modellabmessungen. Sie dienen als plausible Größenverhältnisse und sind keine verbindlichen Herstellermaße.

| Maschine | Länge | Breite | Höhe |
|---|---:|---:|---:|
| Formatkreissäge | 3,20 m | 2,40 m | 1,65 m |
| Abrichthobelmaschine | 2,60 m | 0,85 m | 1,35 m |
| Dickenhobelmaschine | 1,15 m | 1,10 m | 1,25 m |
| Bandsäge | 1,05 m | 0,85 m | 2,00 m |
| Tischfräse | 1,30 m | 1,00 m | 1,45 m |
| Ständerbohrmaschine | 0,70 m | 0,75 m | 1,75 m |
| Langlochbohrmaschine | 1,10 m | 0,90 m | 1,15 m |
| Kantenschleifmaschine | 1,85 m | 0,85 m | 1,35 m |
| Tellerschleifmaschine | 0,75 m | 0,65 m | 1,30 m |
| Kappsäge mit Auflagetisch | 3,50 m | 0,75 m | 1,55 m |
| Breitbandschleifmaschine | 2,00 m | 1,65 m | 2,15 m |
| CNC-Bearbeitungszentrum | 5,20 m | 2,80 m | 2,45 m |
| Kantenanleimmaschine | 4,40 m | 1,10 m | 1,60 m |
| Drechselbank | 1,80 m | 0,65 m | 1,20 m |

Die Modelle können bei einer späteren Weiterentwicklung anhand konkreter Herstellerdaten angepasst werden.

Insbesondere dürfen die charakteristischen Größenverhältnisse der Maschinen nicht verloren gehen.

## 12. Grafische Konstruktion der Maschinen

Die Maschinen werden als eigenständige räumliche geometrische Modelle erstellt.

Verwende keine einfachen zweidimensionalen Maschinenbilder, die lediglich auf der Zeichenfläche gedreht werden.

Die Modelle müssen bei horizontalen Drehungen und Perspektivwechseln geometrisch plausibel bleiben.

Orientiere dich bei Bedarf an tatsächlichen Holzbearbeitungsmaschinen bekannter Hersteller wie Felder, Format4, SCM, Martin, Altendorf oder HOMAG.

Nutze Herstellerabbildungen als konstruktive Referenzen, ohne fremde Produktgrafiken unberechtigt direkt in die Anwendung einzubetten.

### Formatkreissäge

Charakteristische Bestandteile:

- Maschinenständer
- Maschinentisch
- Formatschiebetisch
- Parallelanschlag
- Queranschlag
- Auslegertisch
- Kreissägeblatt
- Schutzhaube
- Bedienbereich

### Abrichthobelmaschine

- Aufgabetisch
- Abnahmetisch
- Fügeanschlag
- Messerwellenbereich
- Schutzvorrichtung
- Maschinenständer

### Dickenhobelmaschine

- Geschlossener Maschinenkörper
- Werkstückdurchlass
- Dickenhobeltisch
- Ein- und Auslaufbereich
- Bedienbereich

### Bandsäge

- Oberes und unteres Rollenradgehäuse
- Sägeband
- Maschinentisch
- Parallelanschlag
- Sägebandführung
- Maschinenständer

### Tischfräse

- Maschinentisch
- Frässpindel beziehungsweise Werkzeugbereich
- Fräsanschlag
- Schutzhaube
- Bedienbereich
- Gegebenenfalls Vorschubapparat

### Ständerbohrmaschine

- Grundplatte
- Standsäule
- Bohrtisch
- Maschinenkopf
- Bohrspindel
- Bedienhebel

### Langlochbohrmaschine

- Maschinenkörper
- Bohraggregat
- Beweglicher Arbeitstisch
- Werkstückspannvorrichtung
- Bedienhebel

### Schleifmaschinen

Die verschiedenen Schleifmaschinen müssen anhand ihres jeweiligen Funktionsprinzips unterscheidbar sein.

- Kantenschleifmaschine mit Schleifband und Auflagetisch
- Tellerschleifmaschine mit Schleifteller
- Breitbandschleifmaschine mit geschlossenem Maschinengehäuse und Werkstückdurchlauf

### CNC-Bearbeitungszentrum

- Maschinenbett
- Auflagetisch beziehungsweise Vakuumtisch
- Bearbeitungsportal
- Bearbeitungskopf
- Bedienbereich
- Schutz- und Gehäuseelemente

### Weitere Maschinen

Kappsäge, Kantenanleimmaschine und Drechselbank müssen ebenfalls mit ihren charakteristischen Bauteilen dargestellt werden.

Die Aufzählungen beschreiben die angestrebten grafischen Erkennungsmerkmale. Sie sind keine vollständigen Maschinenzeichnungen oder Aussagen über den exakten Aufbau eines bestimmten Herstellermodells.

## 13. Bankraum und Werkstatteinrichtungen

Der Bankraum wird nicht automatisch erzeugt.

Der Nutzer richtet diesen selbstständig ein und kann ihn durch frei platzierbare Trennwände vom Maschinenraum abgrenzen.

Folgende acht Elemente stehen in der Bibliothek zur Verfügung:

| Werkstattelement | Modellmaß L × B × H |
|---|---|
| Hobelbank mit Vorder- und Hinterzange | 2,00 × 0,75 × 0,90 m |
| Doppelhobelbank | 2,20 × 1,40 × 0,90 m |
| Schleifarbeitstisch | 1,60 × 0,80 × 0,90 m |
| Werkzeugschrank | 1,20 × 0,55 × 2,00 m |
| Werkbank / Unterschrank | 2,00 × 0,65 × 0,92 m |
| Hängeschrank | 1,20 × 0,40 × 0,70 m |
| Werkzeugwand | 1,80 × 0,10 × 1,10 m |
| Waschbecken mit Unterschrank | 1,20 × 0,65 × 0,90 m |

Hobelbänke sollen anhand ihrer typischen Konstruktion mit Arbeitsplatte, Untergestell und Spannmöglichkeiten eindeutig erkennbar sein.

### Bewusst entfernte Elemente

Folgende Objekte wurden in Version 1.3 aus der auswählbaren Bibliothek entfernt:

- Demonstrationsbank
- Montagetisch
- Werkstatthocker
- Arbeitsbock

Diese Elemente dürfen nicht ohne ausdrücklichen Wunsch erneut in die Bibliothek aufgenommen werden.

Die internen Modelldefinitionen bleiben in Version 1.3 erhalten, damit ältere Projektdateien mit diesen Objekten weiterhin dargestellt werden können.

## 14. Lager und Transport

Folgende acht Elemente stehen zur Verfügung:

| Element | Modellmaß L × B × H |
|---|---|
| Materialregal | 2,00 × 0,65 × 2,10 m |
| Massivholzregal | 3,00 × 0,80 × 2,10 m |
| Plattenlager | 2,80 × 1,10 × 2,30 m |
| Materialwagen | 1,30 × 0,75 × 1,10 m |
| Werkzeugwagen | 0,80 × 0,50 × 0,95 m |
| Rollenbahn | 1,50 × 0,55 × 0,88 m |
| Bretterstapel | 2,50 × 0,60 × 0,35 m |
| Plattenstapel | 2,50 × 1,25 × 0,25 m |

Die Lager- und Transportelemente sollen insbesondere zur Planung der Materialbewegungen und Fertigungsabläufe verwendet werden können.

## 15. Raumbauteile

Folgende sechs Raumbauteile sind verfügbar:

| Raumbauteil | Modellmaß L × B × H |
|---|---|
| Trennwand 1 m | 1,00 × 0,15 × 2,10 m |
| Trennwand 2 m | 2,00 × 0,15 × 2,10 m |
| Trennwand 4 m | 4,00 × 0,15 × 2,10 m |
| Trennwand mit Türöffnung | 2,00 × 0,15 × 2,10 m |
| Fensterwand | 2,40 × 0,15 × 2,10 m |
| Stütze | 0,35 × 0,35 × 2,10 m |

Die Elemente können frei in der Werkstatt platziert und gedreht werden.

Damit sollen beispielsweise folgende Bereiche eingerichtet werden können:

- Maschinenraum
- Bankraum
- Materiallager
- Werkzeuglager
- Abgetrennter Arbeitsbereich

Eine individuell einstellbare Wandlänge ist als spätere Erweiterung vorgesehen und gehört noch nicht zum Funktionsumfang von Version 1.3.

## 16. Technik und Sicherheit

Folgende sechs Elemente stehen zur Verfügung:

| Element | Modellmaß L × B × H |
|---|---|
| Stationäre Absauganlage / Filtereinheit | 1,60 × 0,80 × 2,30 m |
| Mobile Absaugung | 0,85 × 0,55 × 1,70 m |
| Feuerlöscher | 0,26 × 0,24 × 0,63 m |
| Erste-Hilfe-Kasten | 0,40 × 0,18 × 0,30 m |
| Whiteboard | 1,80 × 0,40 × 1,80 m |
| Restholzbehälter | 0,75 × 0,65 × 0,80 m |

Insgesamt umfasst die auswählbare Bibliothek damit 42 räumliche Werkstattelemente sowie vier Raumoptiken.

Menschen und Personenfiguren werden ausdrücklich nicht benötigt.

## 17. Größenverhältnisse

Alle Maschinen, Werkbänke, Schränke und Raumbauteile müssen im gemeinsamen Maßsystem dargestellt werden.

Beispielsweise muss:

- Ein CNC-Bearbeitungszentrum deutlich größer als eine Ständerbohrmaschine sein.
- Eine Hobelbank eine plausible Arbeitshöhe besitzen.
- Eine Bandsäge höher als eine Formatkreissäge sein.
- Ein Feuerlöscher erheblich kleiner als eine Maschine dargestellt werden.
- Ein Plattenlager ausreichend groß für die modellhaft dargestellten Platten sein.

Verändere die Modellgrößen nicht allein zur besseren Erkennbarkeit kleiner Gegenstände.

Bei Bedarf können kleine Objekte eine größere unsichtbare Auswahlfläche erhalten, ohne ihre sichtbaren Abmessungen zu verfälschen.

Die tatsächlichen Modellabmessungen werden im Eigenschaftenfenster angezeigt.

Die Maschinenmodelle sind schematische Planungsmodelle. Herstellerabhängige Einbau- und Aufstellmaße müssen bei konkreten Planungen gesondert geprüft werden.

## 18. Objektbearbeitung

Jedes Werkstattelement soll folgende Funktionen besitzen:

- Auswählen
- Platzieren
- Verschieben
- Drehen
- Beschriften
- Löschen
- Eine Ebene nach vorne verschieben
- Eine Ebene nach hinten verschieben

Die Auswahl eines Objekts wird grafisch hervorgehoben.

### Horizontale Drehung

Die Maschinen werden in Schritten von 22,5° um ihre vertikale Achse gedreht.

Die Drehung kann über einen Button oder einen Schieberegler eingestellt werden.

Winkelbereich:

0° bis 337,5°.

Arbeits- und Materialflächen müssen sich gemeinsam mit der Maschine drehen.

### Keine Höhenverstellung oder Neigung

Maschinen stehen grundsätzlich auf dem Werkstattboden.

Folgende Funktionen aus dem Sporthallenplaner werden nicht benötigt:

- Manuelle Höhenverstellung
- Längsneigung
- Querneigung
- Kippen von Maschinen
- Stapeln von Maschinen

Diese Funktionen dürfen nicht versehentlich wieder in das Eigenschaftenfenster aufgenommen werden.

Hängeschränke, Werkzeugwände und andere Wandobjekte behalten ihre vorgesehene modellhafte Montagehöhe.

Das automatische Auflegen geeigneter kleiner Gegenstände auf Möbel bleibt grundsätzlich erhalten.

## 19. Raster und Einrastfunktion

Die Werkstatt besitzt ein optional aktivierbares Raster.

### Aktueller Rasterabstand

0,25 m beziehungsweise 25 cm.

Bei aktivierter Rasterfunktion rasten Objekte beim Platzieren und Verschieben an den Rasterpunkten ein.

Bei deaktiviertem Raster können Objekte frei positioniert werden.

Das sichtbare Bodenraster ist in größere Abstände von einem Meter unterteilt.

Die numerische Positionseingabe ermöglicht unabhängig davon eine genauere Positionierung.

Die Einrastfunktion darf nicht zu unbeabsichtigten Veränderungen der jeweils verdeckten Raumachse führen.

## 20. Arbeits- und Materialwege

Personenfiguren werden nicht benötigt. Arbeitsabläufe werden ausschließlich über Wege, Pfeile, Linien, Texte und Stationen dargestellt.

### Arbeitswege

Standarddarstellung:

- Blaue Pfeile
- Gestrichelte Linien

### Materialwege

Standarddarstellung:

- Rote Pfeile
- Durchgezogene Linien

### Sonstige Linien

Standarddarstellung:

- Dunkelgrau
- Durchgezogen

Die Standardfarben und Linienarten können verändert werden.

### Weitere Eigenschaften

- Gerade oder gebogene Linien
- Individuelle Farbe
- Durchgezogene oder gestrichelte Darstellung
- Nummerierung
- Beschriftung

Arbeits- und Materialwege werden durch das Anklicken eines Start- und eines Zielpunkts erstellt.

Sie können in der Draufsicht oder isometrischen Ansicht eingezeichnet werden.

Beim Auswählen des Wegewerkzeugs in der Seiten- oder Vorderansicht wechselt das Programm in die Draufsicht, damit beide Bodenkoordinaten eindeutig festgelegt werden können.

Bereits erstellte Wege können ausgewählt und verschoben werden.

Bei einem Perspektivwechsel müssen die Wege ihre tatsächlichen räumlichen Positionen behalten.

## 21. Arbeits- und Sicherheitsflächen

Zu jeder Holzbearbeitungsmaschine können modellhafte Arbeits- und Freiflächen dargestellt werden.

### Darstellung

- Arbeits- und Freiflächen: halbtransparent orange beziehungsweise gelb
- Werkstückwege vor und hinter der Maschine: halbtransparent blau
- Gestrichelte Umrandungen
- Darstellung unterhalb der Maschinenmodelle

Die Flächen können für einzelne Maschinen oder für die gesamte Werkstatt ein- und ausgeblendet werden.

Sie erscheinen in der isometrischen Ansicht und Draufsicht.

### Einstellmöglichkeiten

Für jede Maschine können eingestellt werden:

- Umlaufender Freiraum: 0–5 m
- Werkstückweg je Maschinenende: 0–8 m

Die Werkstückwege orientieren sich in Version 1.3 vereinfachend an der Längsachse der jeweiligen Maschine.

Sie drehen und verschieben sich gemeinsam mit dem Maschinenmodell.

### Hinterlegte Startwerte

| Maschine | Umlaufender Freiraum | Werkstückweg je Ende |
|---|---:|---:|
| Formatkreissäge | 1,00 m | 2,20 m |
| Abrichthobelmaschine | 0,80 m | 1,50 m |
| Dickenhobelmaschine | 0,80 m | 1,80 m |
| Bandsäge | 0,80 m | 0,60 m |
| Tischfräse | 0,80 m | 1,60 m |
| Ständerbohrmaschine | 0,80 m | 0 m |
| Langlochbohrmaschine | 0,80 m | 0,50 m |
| Kantenschleifmaschine | 0,80 m | 0,75 m |
| Tellerschleifmaschine | 0,80 m | 0 m |
| Kappsäge | 0,80 m | 1,50 m |
| Breitbandschleifmaschine | 0,80 m | 1,50 m |
| CNC-Bearbeitungszentrum | 1,00 m | 0 m |
| Kantenanleimmaschine | 0,80 m | 1,20 m |
| Drechselbank | 0,80 m | 0 m |

**Diese Werte sind ausschließlich schematische Modellannahmen und keine vorgeschriebenen Sicherheitsabstände.**

Die Anwendung muss darauf ausdrücklich hinweisen.

Die tatsächlich erforderlichen Flächen hängen unter anderem von Maschinenbauart, Werkstückabmessungen, Bedienposition, Verkehrswegen und Gefährdungsbeurteilung ab.

Die Planungssoftware darf keine automatische Sicherheitsfreigabe erteilen.

Für spätere Weiterentwicklungen soll insbesondere geprüft werden, ob maschinenspezifische Einlauf-, Auslauf- und Bedienbereiche genauer modelliert werden können.

## 22. Textfelder und Stationen

Der Nutzer kann frei platzierbare Textfelder in die Werkstatt einfügen.

Beispielsweise:

- Maschinenbezeichnungen
- Arbeitsaufträge
- Hinweise zur Werkstückbearbeitung
- Bezeichnung von Raumabschnitten
- Materiallager
- Fertigungsschritte
- Organisatorische Hinweise

Die Größe der Textfelder soll sich automatisch an den eingegebenen Text anpassen.

Mehrzeilige Texte müssen möglich sein.

Stationen werden als nummerierte Elemente dargestellt.

Die Nummerierung kann individuell verändert werden.

Beispiel eines vereinfachten Fertigungsablaufs:

1. Massivholzlager
2. Kappsäge
3. Abrichthobelmaschine
4. Dickenhobelmaschine
5. Formatkreissäge
6. Tischfräse
7. Bankraum

Die tatsächliche Reihenfolge hängt vom jeweiligen Werkstück und Fertigungsverfahren ab.

## 23. Ebenensteuerung

Objekte werden abhängig von ihrem Typ und ihrer räumlichen Position in einer sinnvollen Reihenfolge dargestellt.

Die natürliche Ebenenreihenfolge orientiert sich grundsätzlich an:

1. Boden und Raumstruktur
2. Arbeits- und Freiflächen
3. Arbeits- und Materialwegen
4. Maschinen und Werkstattelementen
5. Textfeldern und Stationen

Die räumliche Überdeckung der Maschinen muss bei der Darstellung berücksichtigt werden.

Der Nutzer kann die Darstellungsreihenfolge einzelner Objekte über zwei Buttons verändern:

- Eine Ebene nach vorne
- Eine Ebene nach hinten

Die Bedienung soll dem Prinzip der Ebenensteuerung in Word oder PowerPoint entsprechen.

Die veränderte Ebenenreihenfolge muss beim Speichern und Exportieren erhalten bleiben.

Eine separate komplexe Ebenenverwaltung ist zunächst nicht erforderlich.

## 24. Zoom und Navigation

Folgende Funktionen stehen zur Verfügung:

- Vergrößern
- Verkleinern
- Gesamtansicht wiederherstellen

Der bisherige Zoombereich beträgt 100–300 %.

Bei vergrößerter Darstellung kann die Ansicht am Laptop mit gedrückter Leertaste und Maus beziehungsweise mit der mittleren Maustaste verschoben werden.

Beim Zoom dürfen sich die Maschinenkoordinaten nicht verändern.

Die tatsächliche Raumgröße bleibt ebenfalls unverändert.

Beim Perspektivwechsel soll die Darstellung wieder sinnvoll eingepasst werden.

Eine komfortable Verschiebung der vergrößerten Ansicht per Touch ist für zukünftige Versionen zu überprüfen.

## 25. Arbeitsblattverwaltung

Am unteren Rand der Anwendung befinden sich Arbeitsblätter nach dem Prinzip einer Excel-Arbeitsmappe.

Jedes Arbeitsblatt besitzt einen eigenständigen Werkstattentwurf.

Folgende Funktionen stehen zur Verfügung:

- Neues Arbeitsblatt erstellen
- Zwischen Arbeitsblättern wechseln
- Aktuelles Arbeitsblatt kopieren
- Arbeitsblatt umbenennen
- Arbeitsblatt löschen

Beim Löschen eines Arbeitsblatts erscheint eine Sicherheitsabfrage.

Mindestens ein Arbeitsblatt muss erhalten bleiben.

Neue Arbeitsblätter übernehmen die aktuelle Raumgröße, Raumoptik und die Einstellung zur Anzeige der Arbeitsflächen, starten jedoch ohne Objekte.

Beim Kopieren eines Arbeitsblatts werden alle darin enthaltenen Maschinen, Wege, Beschriftungen und Einstellungen übernommen.

Die kopierten Objekte erhalten eigenständige Identifikationsnummern.

Damit sollen beispielsweise unterschiedliche Werkstattaufteilungen oder Fertigungsabläufe dargestellt werden können.

## 26. Rückgängig und Wiederholen

Die Anwendung besitzt eine Rückgängig- und Wiederherstellen-Funktion.

Diese berücksichtigt insbesondere:

- Platzieren einer Maschine
- Verschieben
- Drehen
- Löschen
- Beschriften
- Ebenenänderungen
- Raumgrößenänderungen
- Wechsel der Raumoptik
- Änderungen der Arbeitsflächen
- Erstellung und Bearbeitung von Arbeitsblättern

Eine vollständige Ziehbewegung soll als ein Arbeitsschritt behandelt werden.

Änderungen an einem Schieberegler sollen nicht für jede einzelne Zwischenposition einen neuen Verlaufseintrag erzeugen.

Die aktuelle Version verwendet eine projektbezogene Verlaufsspeicherung mit bis zu 80 regulären Verlaufseinträgen. Bei zukünftigen Änderungen soll auf eine einheitliche Begrenzung aller Bearbeitungsvorgänge geachtet werden.

### Tastaturbefehle

- Strg/Cmd + Z: Rückgängig
- Strg/Cmd + Y: Wiederholen
- Strg/Cmd + Umschalt + Z: Wiederholen
- Strg/Cmd + S: Projekt speichern
- Entf beziehungsweise Rücktaste: ausgewähltes Objekt löschen
- Esc: aktuellen Bearbeitungsmodus verlassen
- Leertaste und Ziehen: Ansicht verschieben

Beim Schreiben in Text- oder Eingabefeldern dürfen diese Befehle keine unbeabsichtigten Änderungen an der Werkstatt auslösen.

## 27. Speicherung und Projektverwaltung

Die Werkstattplanung wird automatisch lokal im Browser gespeichert, sofern die Browserumgebung dies unterstützt.

Beim erneuten Öffnen soll das zuletzt gespeicherte Projekt wiederhergestellt werden.

### Projektdateien

Zusätzlich können vollständige Projekte als JSON-Datei gespeichert und geöffnet werden.

Gespeichert werden insbesondere:

- Arbeitsblätter
- Arbeitsblattnamen
- Aktives Arbeitsblatt
- Raumabmessungen
- Boden- und Wandoptiken
- Maschinen und Werkstattelemente
- Objektpositionen
- Drehwinkel
- Beschriftungen
- Arbeitswege
- Materialwege
- Stationen
- Ebenenreihenfolge
- Arbeits- und Freiflächen

Ältere Projektdateien sollen nach Möglichkeit weiterhin geöffnet werden können.

Ungültige Projektdateien müssen abgefangen werden, ohne den vorhandenen Entwurf zu zerstören.

Beim Öffnen eines anderen Projekts darf ein vorhandener umfangreicher Entwurf nicht ohne Sicherheitsabfrage überschrieben werden.

Version 1.3 verwendet intern ein Projektdatenformat mit der Versionsnummer 2. Diese interne Datenformatversion ist von der sichtbaren Programmversion zu unterscheiden.

## 28. Export und Druck

Der Werkstattplaner soll vor allem zur Erstellung von Unterrichtsmaterialien und Unterrichtsentwürfen eingesetzt werden.

### Exportformate

- PNG-Bilddatei
- SVG-Vektorgrafik
- PDF über die Browserdruckfunktion
- JSON-Projektdatei

### Exportperspektiven

Vor dem grafischen Export kann zwischen folgenden Perspektiven gewählt werden:

- Isometrische Ansicht
- Draufsicht
- Seitenansicht
- Vorderansicht

Die Exportperspektive kann unabhängig von der aktuellen Bearbeitungsansicht ausgewählt werden.

### Anforderungen an den grafischen Export

- Weißer Hintergrund außerhalb der Werkstatt
- Keine Bedienleisten
- Keine Auswahlrahmen
- Keine Bearbeitungshinweise
- Keine Rasterlinien aus dem Bearbeitungsmodus
- Vollständige Darstellung der Werkstatt
- Erhaltung der Maschinenpositionen
- Erhaltung der Beschriftungen und Wege
- Berücksichtigung der gewählten Arbeitsflächenanzeige

Der PNG-Export wird in Version 1.3 mit der dreifachen Auflösung der zugrunde liegenden SVG-Abmessungen erzeugt.

SVG soll als skalierbares Vektorformat insbesondere für Word und PowerPoint geeignet sein.

Die Druckausgabe soll auf DIN A4 nutzbar sein.

Eine verbindlich maßstäbliche Druckausgabe, beispielsweise im Maßstab 1:50 oder 1:100, gehört noch nicht zum aktuellen Funktionsumfang.

## 29. Didaktischer Nutzen

Der Werkstattplaner soll nicht lediglich ein grafisches Werkzeug zum Platzieren von Maschinen sein.

Er soll den Schülern ermöglichen, fachliche Zusammenhänge zu erkennen.

### Beispielarbeitsauftrag 1 – Werkstatt einrichten

Richten Sie einen Maschinenraum und einen Bankraum für eine Tischlerei ein.

Berücksichtigen Sie:

- Erforderliche Holzbearbeitungsmaschinen
- Maschinenabmessungen
- Materiallager
- Werkbänke
- Arbeitsflächen
- Materialwege
- Organisatorisch sinnvolle Raumaufteilung

Begründen Sie Ihre Maschinenanordnung.

### Beispielarbeitsauftrag 2 – Fertigungsablauf planen

Planen Sie den Fertigungsablauf eines vorgegebenen Massivholzwerkstücks.

Wählen Sie die erforderlichen Maschinen aus und nummerieren Sie die einzelnen Bearbeitungsstationen.

Zeichnen Sie die Materialwege ein und beurteilen Sie, ob die Maschinenanordnung einen sinnvollen Fertigungsablauf ermöglicht.

### Beispielarbeitsauftrag 3 – Serienfertigung

Entwickeln Sie einen Maschinenpark zur Herstellung einer Büromöbelserie.

Berücksichtigen Sie die benötigten Bearbeitungsverfahren, Maschinen, Materialwege und Zwischenlager.

Untersuchen Sie, wie sich unnötige Transportwege reduzieren lassen.

### Beispielarbeitsauftrag 4 – Arbeitssicherheit

Untersuchen Sie einen vorgegebenen Werkstattentwurf hinsichtlich möglicher Planungskonflikte.

Betrachten Sie insbesondere:

- Maschinenaufstellung
- Werkstückbewegungen
- Arbeitsbereiche
- Verkehrswege
- Zugänglichkeit von Sicherheitseinrichtungen

Leiten Sie Verbesserungsvorschläge ab.

Die notwendigen Sicherheitsanforderungen müssen dabei anhand geeigneter Fachunterlagen erarbeitet werden. Die schematischen Flächen des Planers ersetzen diese Arbeit nicht.

## 30. Sinnvolle zukünftige Erweiterungen

Die folgenden Funktionen wurden bereits als mögliche Weiterentwicklung besprochen. Sie sind in Version 1.3 noch nicht vollständig enthalten.

### Priorität 1 – Bemaßungswerkzeug

Zwei Punkte in der Werkstatt auswählen und den tatsächlichen Abstand in Metern anzeigen.

Mögliche Anwendungen:

- Abstand zwischen Maschinen
- Durchgangsbreite
- Raumabmessungen
- Abstand zwischen Werkbänken
- Länge eines Materialwegs

Bemaßungen sollen Bestandteil des grafischen Exports werden können.

### Priorität 2 – Gruppieren, Duplizieren und Sperren

Mehrere Objekte gemeinsam auswählen und:

- Gruppieren
- Verschieben
- Duplizieren
- Drehen
- Sperren
- Entsperren

Damit könnten beispielsweise mehrere Hobelbänke gemeinsam angeordnet werden.

Eine vollständige Gruppierungsfunktion oder Objektduplizierung darf nicht als bereits vorhandene Funktion ausgegeben werden. In Version 1.3 können bislang vollständige Arbeitsblätter kopiert werden.

### Priorität 3 – Individuelle Wandlängen

Trennwände sollen künftig individuell in ihrer Länge einstellbar sein.

Optional können Tür- und Fensteröffnungen angepasst werden.

### Priorität 4 – Überlagerungsprüfung

Die Anwendung soll mögliche Planungskonflikte erkennen:

- Überlappende Maschinenkörper
- Maschinen innerhalb fremder Arbeitsbereiche
- Überlagernde Arbeitsflächen
- Werkstückwege durch Hindernisse
- Objekte außerhalb der Raumgrenzen

Konflikte können farblich hervorgehoben werden.

Eine Überlagerung muss differenziert betrachtet werden: Überschneidungen schematischer Arbeitsflächen bedeuten nicht automatisch einen Sicherheitsverstoß.

### Priorität 5 – Verkehrs- und Fluchtwege

Frei definierbare Bodenflächen mit einstellbarer Breite.

Mögliche Ergänzungen:

- Verkehrswege
- Fluchtwege
- Notausgänge
- Notausgangsschilder
- Sammelstellen

Die tatsächlichen Anforderungen müssen aus geeigneten Fach- und Regelwerksquellen stammen.

### Priorität 6 – Absaug- und Versorgungsleitungen

Frei planbare Leitungen für:

- Maschinenabsaugung
- Stromversorgung
- Druckluft

Diese Leitungen sollen unabhängig ein- und ausgeblendet werden können.

### Weitere mögliche Bibliothekselemente

- Stehende Plattensäge
- Furnierpresse
- Verleimständer
- Zwingenwagen
- Lackierplatz mit Absaugwand
- Restplattenlager
- Not-Aus-Schalter

Weitere Maschinen werden nur ergänzt, wenn sie einen konkreten Nutzen für den Unterricht besitzen.

### Weitere optionale Funktionen

- Automatische Inventarliste
- Werkstattflächenberechnung
- Berechnung von Materialweglängen
- Maschinenabmessungen individuell einstellen
- Maßstäbliche Druckausgabe
- Druckbare Legende
- Mehrere Werkstatträume innerhalb eines Entwurfs

Diese Erweiterungen sind nicht automatisch umzusetzen. Sie dienen als Entwicklungsübersicht und werden nach konkretem Bedarf ausgewählt.

## 31. Fachliche und technische Qualitätskontrolle

Prüfe bei jeder Weiterentwicklung sämtliche betroffenen Funktionen.

### Prüffall 1 – Startzustand

Beim erstmaligen Öffnen ohne vorhandene lokale Speicherung muss erscheinen:

- Leere Werkstatt
- Raumgröße 22 × 15 m
- Grundfläche 330 m²
- Isometrische Ansicht
- Betonboden
- Keine Personen
- Keine automatisch platzierten Maschinen

### Prüffall 2 – Raumoptik

Wähle einen Holzboden.

Platziere anschließend mehrere Maschinen, drehe und verschiebe sie.

Die gewählte Bodenoptik muss unverändert bleiben.

Die Wände dürfen keinen dunklen Sockelstreifen besitzen.

### Prüffall 3 – Raumgröße

Verändere die Raumgröße von 22 × 15 m auf 18 × 12 m.

Die neue Grundfläche muss 216 m² betragen.

Eine Formatkreissäge muss weiterhin ihre Modellabmessungen von 3,20 × 2,40 m besitzen.

Ihre Größe darf nicht proportional zur Werkstatt skaliert werden.

Teste außerdem die Verkleinerung mit Maschinen, die außerhalb der neuen Raumgrenzen liegen würden.

### Prüffall 4 – Perspektivwechsel

Platziere eine Maschine bei:

- X = 8,00 m
- Y = 6,00 m

Wechsle zwischen allen vier Perspektiven.

Die Position muss unverändert bleiben.

Verschiebe die Maschine anschließend in der Seitenansicht um einen Meter entlang der sichtbaren Raumachse.

Erwartetes Ergebnis:

- X = 9,00 m
- Y = 6,00 m

Verschiebe sie in der Vorderansicht entlang der anderen Raumachse.

Die jeweils nicht sichtbare Koordinate muss unverändert bleiben.

### Prüffall 5 – Drehung

Drehe eine Formatkreissäge um:

- 22,5°
- 45°
- 90°
- 180°
- 270°

Das Maschinenmodell und die zugehörigen Arbeitsflächen müssen gemeinsam gedreht werden.

Die Maschine darf dabei weder angehoben noch geneigt werden.

### Prüffall 6 – Raster

Bei aktiviertem Raster müssen Maschinen in 0,25-m-Schritten positionierbar sein.

Bei deaktiviertem Raster müssen Zwischenpositionen möglich sein.

Die sichtbare Rasterung und die tatsächliche Einrastfunktion dürfen nicht verwechselt werden.

### Prüffall 7 – Arbeitsflächen

Platziere eine Maschine und verändere:

- Umlaufenden Freiraum
- Werkstückweg
- Drehwinkel
- Position

Die dargestellten Arbeitsflächen müssen unmittelbar angepasst werden.

Teste das Ein- und Ausblenden sowohl für einzelne Maschinen als auch für die gesamte Werkstatt.

### Prüffall 8 – Bibliothek

Überprüfe sämtliche 42 auswählbaren Werkstattelemente in allen vier Perspektiven.

Besonders zu prüfen sind:

- Fehlende Flächen
- Falsche Größenverhältnisse
- Unplausible Überdeckungen
- Fehlende Bauteile
- Grafikfehler beim Drehen
- Fehlerhafte Auswahlflächen

Die vier ausdrücklich entfernten Objekte dürfen nicht in der auswählbaren Bibliothek erscheinen.

### Prüffall 9 – Arbeitsblätter

Erstelle einen eingerichteten Maschinenraum.

Kopiere das Arbeitsblatt.

Verändere anschließend die Maschinenpositionen in der Kopie.

Der ursprüngliche Entwurf darf dadurch nicht verändert werden.

### Prüffall 10 – Speicherung und Export

Speichere einen vollständigen Entwurf als Projektdatei.

Öffne ihn erneut und überprüfe:

- Raumgröße
- Raumoptik
- Maschinenpositionen
- Drehungen
- Wege
- Arbeitsflächen
- Texte
- Arbeitsblätter

Teste anschließend den PNG- und SVG-Export in sämtlichen Perspektiven sowie die Druckausgabe.

### Weitere technische Prüfungen

- JavaScript-Syntax
- Laufzeitfehler im Browser
- Mausbedienung
- Touchbedienung
- Auswahl und Verschieben in allen Perspektiven
- Unterschiedliche Bildschirmgrößen
- Rückgängig und Wiederholen
- Lokale Speicherung
- Kompatibilität älterer Projektdateien
- Ungültige Eingabewerte
- Überprüfung sämtlicher Exportfunktionen

Eine reine Syntaxprüfung ersetzt keinen funktionalen und visuellen Browsertest.

## 32. Fachliche Anforderungen an zukünftige Recherchen

Wenn Maschinenmodelle, Sicherheitsbereiche oder Werkstattkonstruktionen ergänzt werden, verwende nachvollziehbare fachliche Grundlagen.

Geeignete Quellen können sein:

- Herstellerunterlagen
- Maschinenaufstellpläne
- Technische Datenblätter
- Informationen der Berufsgenossenschaft Holz und Metall
- Veröffentlichungen der DGUV
- Einschlägige Arbeitsstättenregeln
- Fachbücher der Holztechnik

Unterscheide ausdrücklich zwischen:

- Tatsächlichen Herstellerangaben
- Rechtlichen oder normativen Anforderungen
- Fachlichen Empfehlungen
- Vereinfachten Modellannahmen

Erfinde keine Maschinenabmessungen, vorgeschriebenen Sicherheitsabstände oder Normvorgaben.

Wenn genaue Daten fehlen, kennzeichne die verwendeten Werte als schematische Modellannahmen.

Der Werkstattplaner darf keine Aussage treffen, dass eine Werkstatt allein aufgrund der grafischen Planung sicher oder regelkonform eingerichtet ist.

## 33. Regeln für zukünftige Weiterentwicklungen

Beachte bei jeder Änderung:

1. Erhalte das bestehende Design.
2. Erhalte alle nicht ausdrücklich zu ändernden Funktionen.
3. Verwende ein gemeinsames räumliches Datenmodell.
4. Erhalte plausible Größenverhältnisse.
5. Verändere die Raumoptik nicht unbeabsichtigt.
6. Erhalte die Bearbeitung in allen vier Perspektiven.
7. Verwende keine Personenfiguren.
8. Ergänze keine Höhen- oder Neigungsfunktion für Maschinen.
9. Stelle Maschinen grundsätzlich auf den Werkstattboden.
10. Füge entfernte Bibliothekselemente nicht ohne Auftrag erneut hinzu.
11. Vermeide unnötige Schaltflächen.
12. Berücksichtige den Unterrichtsbezug.
13. Prüfe neue Funktionen auf ihre Wechselwirkungen.
14. Benenne fachliche und technische Unsicherheiten.
15. Prüfe den vollständigen Code vor der Übergabe.
16. Gib ausschließlich tatsächlich durchgeführte Tests als bestanden aus.

Wenn eine vorgeschlagene Änderung fachlich problematisch oder didaktisch wenig sinnvoll ist, weise mich darauf hin und begründe eine geeignetere Lösung.

## 34. Ausgabe und Übergabe

Stelle nach jeder abgeschlossenen Weiterentwicklung folgende Dateien zur Verfügung:

- Vollständige, eigenständig funktionsfähige HTML-Datei
- Inhaltlich identische TXT-Datei mit dem vollständigen Quellcode

Beispiel für die nächste Version:

Werkstattplaner_Holztechnik_v1_4.html

Werkstattplaner_Holztechnik_v1_4.txt

Erhöhe die Versionsnummer nachvollziehbar.

Stelle beide Dateien über funktionierende Downloadlinks zur Verfügung.

Fasse anschließend zusammen:

- Welche Änderungen umgesetzt wurden.
- Welche bisherigen Funktionen erhalten geblieben sind.
- Welche technischen und fachlichen Prüfungen durchgeführt wurden.
- Welche Einschränkungen noch bestehen.
- Ob ein echter iPad-Test stattgefunden hat.

Liefere keine unvollständigen Codeausschnitte, wenn eine vollständige Programmversion angefordert wurde.

## 35. Bekannte Grenzen der Version 1.3

Bei einer Weiterentwicklung sind insbesondere folgende Punkte zu berücksichtigen:

- Die Maschinenabmessungen sind überwiegend schematische Modellannahmen.
- Die Arbeitsflächen stellen keine geprüften Sicherheitsabstände dar.
- Die Werkstückwege werden vereinfachend entlang der Maschinenlängsachse dargestellt.
- Eine automatische Kollisionsprüfung ist noch nicht integriert.
- Eine automatische Fluchtwegprüfung ist noch nicht integriert.
- Ein Bemaßungswerkzeug fehlt.
- Individuell einstellbare Wandlängen fehlen.
- Gruppierung und Sperrung einzelner Objekte fehlen.
- Frei verlegbare Absaug- und Versorgungsleitungen fehlen.
- Die Raumgrenzenprüfung ist noch nicht für alle möglichen Überstände vollständig ausgearbeitet.
- Eine verbindlich maßstäbliche Druckausgabe fehlt.
- Die dauerhafte lokale Speicherung hängt von der jeweiligen Browserumgebung ab.
- Die Touchbedienung und der Export sollen auf tatsächlichen iPads regelmäßig überprüft werden.

Diese Punkte dürfen nicht als bereits vollständig umgesetzte Funktionen ausgegeben werden.

**Grundsatz: Der Werkstattplaner soll ein fachlich nachvollziehbares, anschauliches und einfach bedienbares Planungswerkzeug für den Holztechnikunterricht sein. Die Schüler sollen ihre Werkstatt selbstständig planen, fachliche Zusammenhänge erkennen und ihre Entscheidungen begründen.**
