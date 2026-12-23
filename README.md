# physik-simulationen

Physik-Simulationen für den Schulunterricht, erstellt mit Claude. In HTML, passend für die Nutzung am iPad und in Moodle.

> **Hinweis:** Die Simulationen wurden mit Hilfe von KI (Claude) erstellt. Ihre physikalische Korrektheit wurde nicht systematisch geprüft. Bitte vor dem Einsatz im Unterricht selbst kontrollieren. Jede Simulation zeigt dazu unten rechts dauerhaft die Zeile „Mit KI erstellt · Physik nicht geprüft · Ergebnisse kritisch prüfen“.

**Startseite mit allen Simulationen:** https://simulationen.familiemueller.space/

Die alte Adresse https://benevonmattheis88.github.io/physik-simulationen/ leitet automatisch dorthin weiter, alte Links und QR-Codes funktionieren also weiter.

## Aufbau

Die Ordner sind erst nach Thema, dann nach Stufe (Unterstufe, Mittelstufe, Oberstufe) gegliedert. Darin liegen die Simulationen.

```
index.html                    Startseite mit allen Simulationen
CNAME                         eigene Adresse (simulationen.familiemueller.space) für GitHub Pages
datenschutz.html              Datenschutzhinweis
versionen.html                Ältere Versionen: archivierte Stände und Links zum GitHub-Verlauf
aenderungen.html              Änderungsliste aller Simulationen (Daten für „Neu seit deinem letzten Besuch“)
MITMACHEN.md                  Anleitung und Regeln für Gastbeiträge anderer Lehrkräfte
vorlage/
  Vorlage_Simulation.html     Vorlage mit allen Pflichtbausteinen (Beispiel: Federpendel), keine eigene Simulation
mechanik/
  oberstufe/
    Bewegungsdiagramme.html
    Gravitationsfeld.html      Gravitationsfeld, potentielle Energie, Fluchtgeschwindigkeit, Satelliten, Tag und Monat, Kepler
    Gravitationslabor.html
    Kreisbewegung.html
    Kurvenlabor.html
    Stosslabor.html
    Unfallgutachten.html       Stöße in der Ebene: Kreuzungsunfall, Impulspfeile, Reibung und Rutschweg, Gutachten aus der Rutschspur
    Wurflabor.html             Würfe senkrecht, waagerecht, schräg (auch Weitsprung), mit und ohne Luft, früher gedacht (Aristoteles, Impetus), Zielwurf
elektrizitaet/
  mittelstufe/
    Stromkreis_Labor.html
    Ersatzwiderstand_herleiten.html
    Heiss_Kaltleiter.html      Heißleiter (NTC) und Kaltleiter (PTC): R-ϑ- und U-I-Diagramm
  oberstufe/
    Feldlabor.html             elektrisches Feld: Ladungen, Feldlinien, Äquipotentiallinien, Plattenkondensator
    Speicherlabor.html         Kondensator laden und entladen, Treppenhauslicht mit 30 s Leuchtdauer
    Teilchen_in_Feldern.html   Elektronen im E-Feld, Fadenstrahlrohr (e/m), Wien-Filter
magnetismus/
  mittelstufe/
    Induktion_entdecken.html   Magnet und Spule, Generator, Energiefluss (Klasse 8 bis 10)
  oberstufe/
    Magnetfeldlabor.html       Stabmagnete und Kompassnadeln, versteckter Magnet, Felder addieren
    Induktionslabor.html       Spule im Magnetfeld, Fluss und Spannung, Spannungskurven nachfahren
energie/
  mittelstufe/
    Energiefluss_Baukasten.html
  oberstufe/
    Patentamt.html             Lernspiel: sieben Wundermaschinen mit Energiebilanz und Entropiebilanz prüfen (Leistungskurs)
kernphysik/
  mittelstufe/
    Kernlabor.html
    Kernlabor_einzeln/        jeder Reiter des Kernlabors als eigene Seite
    Fusionslabor.html
optik/
  mittelstufe/
    Prisma_Labor.html
  oberstufe/
    Beugungslabor.html        Beugung an Einzelspalt, Doppelspalt und Gitter
archiv/                       eingefrorene ältere Stände, gleiche Ordnerstruktur,
                              Dateiname mit Datum, z. B. Kurvenlabor_2026-10-28.html
```

## Nutzung

- Jede Simulation ist eine eigenständige HTML-Datei ohne Nachladen aus dem Netz.
- Link für eine Simulation: `https://simulationen.familiemueller.space/` plus Ordner und Dateiname, z. B. `.../mechanik/oberstufe/Kurvenlabor.html`. Groß- und Kleinschreibung zählt.
- Auf der Startseite gibt es bei jeder Simulation einen Knopf „HTML-Datei herunterladen“, z. B. zum Hochladen in Moodle oder für die Offline-Nutzung.
- In Moodle als Aktivität „Link/URL“ mit Anzeige „Im neuen Fenster“ einbinden, oder die Datei herunterladen und als Aktivität „Datei“ hochladen.
- Dateien bitte nicht umbenennen oder verschieben, sonst funktionieren Links und QR-Codes nicht mehr.
- Ältere Stände: Seite „Ältere Versionen“ (`versionen.html`, verlinkt von der Startseite). Archivierte Stände in `archiv/` laufen direkt im Browser und werden nicht mehr verändert (außer KI-Hinweis), ihre Links bleiben fest. Alle übrigen Stände findet man im GitHub-Verlauf der jeweiligen Datei.
- Startseite: Wer schon einmal da war, sieht oben „Neu seit deinem letzten Besuch“ mit den seitdem geänderten Simulationen. Der Besuchszeitpunkt bleibt nur im eigenen Browser. **Jede Änderung an einer Simulation bekommt einen Eintrag in `aenderungen.html`** (Datenblock `aenderungsdaten`: Zeitpunkt, Simulation, kurzer Text).
- Änderungen an `Kernlabor.html` müssen auch in die Dateien in `Kernlabor_einzeln/` übernommen werden.
- Startseite in drei Teilen: oben **Lernmodule** (zum Selbstlernen mit Rückmeldung und Ergebnis-Übersicht für Moodle: Ersatzwiderstand, Aufgaben im Energiefluss-Baukasten, Nachfahren in den Bewegungsdiagrammen), dann **Lernaufgaben mit Kontext** (Geschichte, Rolle und ein eigenes Ergebnis zum Ausdrucken: Patentamt, Unfallgutachten), darunter die **Simulationen** zum Vorführen und Erkunden, nach Thema sortiert. Die Dateien liegen trotzdem alle im Themenordner.
- **Vorschaubilder auf der Startseite:** Jede Karte zeigt oben ein kleines Bild der Simulation (Screenshot im iPad-Querformat, 480 × 347 Pixel, WebP). Die Bilder stecken als data-URL direkt in `index.html`, es gibt also keine Bilddateien im Repository und nichts wird aus dem Netz geladen. Das Raster zeigt höchstens 4 Karten nebeneinander und geht auf schmaleren Bildschirmen automatisch auf 3, 2 oder 1 Spalte zurück (iPad quer: 3, iPad hochkant: 2, Handy: 1). Neue Simulationen bekommen ebenfalls ein Vorschaubild.
- Einzelne Reiter lassen sich direkt verlinken, siehe [Direktlinks zu einzelnen Reitern](#direktlinks-zu-einzelnen-reitern).
- **Startleiste für den Beamer:** Blendet man das Bedienfeld aus, bleiben die wichtigsten Knöpfe (z. B. Start, Zurück, Messwert notieren) als kleine Leiste sichtbar. Welche das sind, steht in jeder Datei im Block „Startleiste“ (`WAHL`).
- **KI-Zeile:** steht in einem eigenen Streifen am unteren Rand. Die Höhe `--ki` wird von der Höhe der Simulation abgezogen, deshalb verdeckt der Streifen nichts.
- **Was ist vereinfacht?** In jeder Simulation steht in der grauen KI-Zeile unten rechts der Link „ⓘ Was ist vereinfacht?“ (auf dem Handy nur „ⓘ“). Er öffnet eine kurze Liste der wichtigsten Vereinfachungen des Modells. Der Inhalt steht in jeder Datei im Block `<template id="vereinfachungen">`.
- **QR-Codes zum Ausdrucken:** Auf der Startseite hat jede Simulation den Knopf „▦ QR-Codes zum Ausdrucken“. Er öffnet `qr-codes.html`: Simulation und gewünschten Reiter wählen, Größe wählen (2,5 cm: 48 Stück, 3,5 cm: 20, 5 cm: 12, 8 cm: 4 pro A4-Blatt), dann „PDF herunterladen“ oder „Direkt drucken“. Ausschneiden entlang der gestrichelten Linien. Die PDF entsteht im Browser, nichts wird ins Netz geschickt. Direktlink, z. B. `qr-codes.html?sim=wurflabor&teil=%23zielwurf&groesse=mittel`. Neue Simulationen und Reiter in `qr-codes.html` (Liste `SIMS`) ergänzen.
- **Messwerte als Tabelle:** Viele Simulationen speichern notierte Messwerte mit „⤓ Tabelle“ als CSV-Datei (öffnet sich in Excel oder Numbers).

## Mitmachen

Andere Lehrkräfte können mit ihrem eigenen Claude neue Simulationen beitragen. Wie das geht und welche Regeln gelten, steht in [MITMACHEN.md](MITMACHEN.md). Beiträge kommen als Pull Request aus einer eigenen Kopie (Fork) und erscheinen erst nach Prüfung und Freigabe auf der Seite. Bestehende Simulationen werden dabei nicht verändert. Die Vorlage [vorlage/Vorlage_Simulation.html](vorlage/Vorlage_Simulation.html) enthält alle Pflichtbausteine (KI-Zeile, A−/A+, Vollbild, Bedienfeld, Startleiste, Handy-Layout mit Drehhinweis, Direktlinks).

## Direktlinks zu einzelnen Reitern

Hängt man an den Link einer Simulation `#` und den Namen eines Reiters an, öffnet sie sich gleich in diesem Reiter. Beim Umschalten zeigt die Adresszeile immer den passenden Direktlink, man kann ihn also auch einfach von dort kopieren. Ohne `#…` startet die Simulation wie bisher.

- Das funktioniert mit Links (z. B. Moodle-Aktivität „Link/URL“, QR-Code). Bei einer in Moodle hochgeladenen Datei kann man kein `#…` anhängen.
- Für das Kernlabor gibt es zusätzlich weiterhin die Einzelseiten in `Kernlabor_einzeln/` (nur ein Reiter, ohne Reiterleiste).

### Kernlabor

| Reiter | Direktlink |
|---|---|
| Atomkern bauen | https://simulationen.familiemueller.space/kernphysik/mittelstufe/Kernlabor.html#bau |
| Rutherford | https://simulationen.familiemueller.space/kernphysik/mittelstufe/Kernlabor.html#rutherford |
| Zerfälle | https://simulationen.familiemueller.space/kernphysik/mittelstufe/Kernlabor.html#zerfall |
| Ablenkung | https://simulationen.familiemueller.space/kernphysik/mittelstufe/Kernlabor.html#ablenkung |
| Abschirmung | https://simulationen.familiemueller.space/kernphysik/mittelstufe/Kernlabor.html#abschirmung |
| Strahlenschutz | https://simulationen.familiemueller.space/kernphysik/mittelstufe/Kernlabor.html#strahlenschutz |
| Halbwertszeit | https://simulationen.familiemueller.space/kernphysik/mittelstufe/Kernlabor.html#halbwertszeit |
| Spaltung | https://simulationen.familiemueller.space/kernphysik/mittelstufe/Kernlabor.html#spaltung |
| Spaltung: Ablauf | https://simulationen.familiemueller.space/kernphysik/mittelstufe/Kernlabor.html#ablauf |
| Kettenreaktion | https://simulationen.familiemueller.space/kernphysik/mittelstufe/Kernlabor.html#kette |
| Reaktor | https://simulationen.familiemueller.space/kernphysik/mittelstufe/Kernlabor.html#reaktor |

### Fusionslabor

| Reiter | Direktlink |
|---|---|
| Verschmelzen | https://simulationen.familiemueller.space/kernphysik/mittelstufe/Fusionslabor.html#verschmelzen |
| Woher kommt die Energie? | https://simulationen.familiemueller.space/kernphysik/mittelstufe/Fusionslabor.html#energie |
| Sonne | https://simulationen.familiemueller.space/kernphysik/mittelstufe/Fusionslabor.html#sonne |
| Fusionsreaktor | https://simulationen.familiemueller.space/kernphysik/mittelstufe/Fusionslabor.html#reaktor |
| Spaltung und Fusion | https://simulationen.familiemueller.space/kernphysik/mittelstufe/Fusionslabor.html#vergleich |

### Stromkreis-Labor

| Reiter | Direktlink |
|---|---|
| Widerstand | https://simulationen.familiemueller.space/elektrizitaet/mittelstufe/Stromkreis_Labor.html#widerstand |
| Reihe (Widerstände) | https://simulationen.familiemueller.space/elektrizitaet/mittelstufe/Stromkreis_Labor.html#reihe-widerstaende |
| Parallel (Widerstände) | https://simulationen.familiemueller.space/elektrizitaet/mittelstufe/Stromkreis_Labor.html#parallel-widerstaende |
| Lampe | https://simulationen.familiemueller.space/elektrizitaet/mittelstufe/Stromkreis_Labor.html#lampe |
| Reihe (Lampen) | https://simulationen.familiemueller.space/elektrizitaet/mittelstufe/Stromkreis_Labor.html#reihe-lampen |
| Parallel (Lampen) | https://simulationen.familiemueller.space/elektrizitaet/mittelstufe/Stromkreis_Labor.html#parallel-lampen |
| Gemischt | https://simulationen.familiemueller.space/elektrizitaet/mittelstufe/Stromkreis_Labor.html#gemischt |
| Kennlinie | https://simulationen.familiemueller.space/elektrizitaet/mittelstufe/Stromkreis_Labor.html#kennlinie |
| Draht | https://simulationen.familiemueller.space/elektrizitaet/mittelstufe/Stromkreis_Labor.html#draht |
| Aufgabe 1 | https://simulationen.familiemueller.space/elektrizitaet/mittelstufe/Stromkreis_Labor.html#aufgabe-1 |
| Aufgabe 2 | https://simulationen.familiemueller.space/elektrizitaet/mittelstufe/Stromkreis_Labor.html#aufgabe-2 |
| Aufgabe 3 | https://simulationen.familiemueller.space/elektrizitaet/mittelstufe/Stromkreis_Labor.html#aufgabe-3 |
| Aufgabe 4 | https://simulationen.familiemueller.space/elektrizitaet/mittelstufe/Stromkreis_Labor.html#aufgabe-4 |

Mit Elektronen als Ladungsträgern: `?ladung=elektronen` vor das `#` setzen, z. B. https://simulationen.familiemueller.space/elektrizitaet/mittelstufe/Stromkreis_Labor.html?ladung=elektronen#aufgabe-1

Mit Wechselspannung starten: `?spannung=wechsel` vor das `#` setzen, z. B. https://simulationen.familiemueller.space/elektrizitaet/mittelstufe/Stromkreis_Labor.html?spannung=wechsel#lampe (beides zusammen: `?ladung=elektronen&spannung=wechsel`)

### Ersatzwiderstand herleiten

| Reiter | Direktlink |
|---|---|
| 1 · Parallel | https://simulationen.familiemueller.space/elektrizitaet/mittelstufe/Ersatzwiderstand_herleiten.html#parallel |
| 2 · Reihe | https://simulationen.familiemueller.space/elektrizitaet/mittelstufe/Ersatzwiderstand_herleiten.html#reihe |
| 3 · Übungen | https://simulationen.familiemueller.space/elektrizitaet/mittelstufe/Ersatzwiderstand_herleiten.html#uebungen |
| 4 · Übersicht | https://simulationen.familiemueller.space/elektrizitaet/mittelstufe/Ersatzwiderstand_herleiten.html#uebersicht |

### Heißleiter und Kaltleiter

| Reiter | Direktlink |
|---|---|
| Heißleiter | https://simulationen.familiemueller.space/elektrizitaet/mittelstufe/Heiss_Kaltleiter.html#heissleiter |
| Kaltleiter | https://simulationen.familiemueller.space/elektrizitaet/mittelstufe/Heiss_Kaltleiter.html#kaltleiter |
| Vergleich | https://simulationen.familiemueller.space/elektrizitaet/mittelstufe/Heiss_Kaltleiter.html#vergleich |
| Bauteile | https://simulationen.familiemueller.space/elektrizitaet/mittelstufe/Heiss_Kaltleiter.html#bauteile |

### Energiefluss-Baukasten

| Reiter | Direktlink |
|---|---|
| Frei bauen | https://simulationen.familiemueller.space/energie/mittelstufe/Energiefluss_Baukasten.html#frei |
| Aufgaben (Liste) | https://simulationen.familiemueller.space/energie/mittelstufe/Energiefluss_Baukasten.html#aufgaben |
| Aufgabe Fahrraddynamo | https://simulationen.familiemueller.space/energie/mittelstufe/Energiefluss_Baukasten.html#aufgabe-fahrraddynamo |
| Aufgabe Wasserkocher | https://simulationen.familiemueller.space/energie/mittelstufe/Energiefluss_Baukasten.html#aufgabe-wasserkocher |
| Aufgabe Solarventilator | https://simulationen.familiemueller.space/energie/mittelstufe/Energiefluss_Baukasten.html#aufgabe-solarventilator |
| Aufgabe Föhn (nur Standardmodus) | https://simulationen.familiemueller.space/energie/mittelstufe/Energiefluss_Baukasten.html#aufgabe-foehn |
| Aufgabe Auto (schaltet in den Expertenmodus) | https://simulationen.familiemueller.space/energie/mittelstufe/Energiefluss_Baukasten.html#aufgabe-auto |
| Aufgabe Wasserkraftwerk | https://simulationen.familiemueller.space/energie/mittelstufe/Energiefluss_Baukasten.html#aufgabe-wasserkraftwerk |
| Aufgabe Zentralheizung (schaltet in den Expertenmodus) | https://simulationen.familiemueller.space/energie/mittelstufe/Energiefluss_Baukasten.html#aufgabe-zentralheizung |
| Aufgabe Kohlekraftwerk (schaltet in den Expertenmodus) | https://simulationen.familiemueller.space/energie/mittelstufe/Energiefluss_Baukasten.html#aufgabe-kohlekraftwerk |
| Übersicht (Ergebnisse) | https://simulationen.familiemueller.space/energie/mittelstufe/Energiefluss_Baukasten.html#uebersicht |

Der Baukasten startet im **Standardmodus** (weniger Träger und Umlader, Ausschnitte erlaubt). Mit `?modus=experte` vor dem `#` öffnet er im Expertenmodus, z. B. https://simulationen.familiemueller.space/energie/mittelstufe/Energiefluss_Baukasten.html?modus=experte#aufgaben, mit `?modus=standard` wieder im Standardmodus. Ohne Angabe gilt der zuletzt gewählte Modus.

### Bewegungsdiagramme

| Reiter | Direktlink |
|---|---|
| Bewegungen | https://simulationen.familiemueller.space/mechanik/oberstufe/Bewegungsdiagramme.html#bewegungen |
| Selbst steuern | https://simulationen.familiemueller.space/mechanik/oberstufe/Bewegungsdiagramme.html#selbst-steuern |
| Nachfahren | https://simulationen.familiemueller.space/mechanik/oberstufe/Bewegungsdiagramme.html#nachfahren |
| Übersicht (Ergebnisse beim Nachfahren) | https://simulationen.familiemueller.space/mechanik/oberstufe/Bewegungsdiagramme.html#uebersicht |

### Gravitationsfeld

| Reiter | Direktlink |
|---|---|
| Feld | https://simulationen.familiemueller.space/mechanik/oberstufe/Gravitationsfeld.html#feld |
| Energie | https://simulationen.familiemueller.space/mechanik/oberstufe/Gravitationsfeld.html#energie |
| Fluchtgeschwindigkeit | https://simulationen.familiemueller.space/mechanik/oberstufe/Gravitationsfeld.html#fluchtgeschwindigkeit |
| Satelliten | https://simulationen.familiemueller.space/mechanik/oberstufe/Gravitationsfeld.html#satelliten |
| Tag und Monat | https://simulationen.familiemueller.space/mechanik/oberstufe/Gravitationsfeld.html#tag-und-monat |
| Kepler | https://simulationen.familiemueller.space/mechanik/oberstufe/Gravitationsfeld.html#kepler |

### Gravitationslabor

| Reiter | Direktlink |
|---|---|
| Labor | https://simulationen.familiemueller.space/mechanik/oberstufe/Gravitationslabor.html#labor |
| Weltall | https://simulationen.familiemueller.space/mechanik/oberstufe/Gravitationslabor.html#weltall |
| Drehwaage | https://simulationen.familiemueller.space/mechanik/oberstufe/Gravitationslabor.html#drehwaage |

### Kreisbewegung

| Reiter | Direktlink |
|---|---|
| Beschreiben | https://simulationen.familiemueller.space/mechanik/oberstufe/Kreisbewegung.html#beschreiben |
| Kraft | https://simulationen.familiemueller.space/mechanik/oberstufe/Kreisbewegung.html#kraft |

### Kurvenlabor

| Reiter | Direktlink |
|---|---|
| Kurve | https://simulationen.familiemueller.space/mechanik/oberstufe/Kurvenlabor.html#kurve |
| Kettenkarussell | https://simulationen.familiemueller.space/mechanik/oberstufe/Kurvenlabor.html#kettenkarussell |
| Looping | https://simulationen.familiemueller.space/mechanik/oberstufe/Kurvenlabor.html#looping |

### Stoßlabor (Fälle)

| Reiter | Direktlink |
|---|---|
| Demo C: elastisch m/m | https://simulationen.familiemueller.space/mechanik/oberstufe/Stosslabor.html#fall-c |
| A: plastisch m/m | https://simulationen.familiemueller.space/mechanik/oberstufe/Stosslabor.html#fall-a |
| B: plastisch 2m/m | https://simulationen.familiemueller.space/mechanik/oberstufe/Stosslabor.html#fall-b |
| D: elastisch 2m/m | https://simulationen.familiemueller.space/mechanik/oberstufe/Stosslabor.html#fall-d |
| E: elastisch m/2m | https://simulationen.familiemueller.space/mechanik/oberstufe/Stosslabor.html#fall-e |
| F: Gegenstoß | https://simulationen.familiemueller.space/mechanik/oberstufe/Stosslabor.html#fall-f |
| G: plastischer Gegenstoß | https://simulationen.familiemueller.space/mechanik/oberstufe/Stosslabor.html#fall-g |
| H: teilelastisch m/2m (früher „Hausaufgabe“) | https://simulationen.familiemueller.space/mechanik/oberstufe/Stosslabor.html#hausaufgabe |

### Unfallgutachten

| Reiter | Direktlink |
|---|---|
| Erforschen | https://simulationen.familiemueller.space/mechanik/oberstufe/Unfallgutachten.html#erforschen |
| Reibung (Versuch) | https://simulationen.familiemueller.space/mechanik/oberstufe/Unfallgutachten.html#reibung |
| Reibung (Herleitung) | https://simulationen.familiemueller.space/mechanik/oberstufe/Unfallgutachten.html#herleitung |
| Gutachten | https://simulationen.familiemueller.space/mechanik/oberstufe/Unfallgutachten.html#gutachten |

Lehreransicht mit Formeln und Luftkissentisch: `-lehrer` anhängen, z. B. `Unfallgutachten.html#gutachten-lehrer`.

### Patentamt

Ohne `#…` beginnt das Spiel bei Akte 1. Der Spielstand bleibt nur, bis der Tab geschlossen wird. Für eine spätere Stunde kann man deshalb bei einer anderen Akte einsteigen, die früheren gelten dann als geprüft. Ab `#fall3` ist die Entropieregel schon im Regelbuch.

| Einstieg | Direktlink |
|---|---|
| Akte 1: Dauerläufer | https://simulationen.familiemueller.space/energie/oberstufe/Patentamt.html#fall1 |
| Akte 2: Meeresmotor | https://simulationen.familiemueller.space/energie/oberstufe/Patentamt.html#fall2 |
| Akte 3: Alles-Heizer | https://simulationen.familiemueller.space/energie/oberstufe/Patentamt.html#fall3 |
| Akte 4: Supermotor | https://simulationen.familiemueller.space/energie/oberstufe/Patentamt.html#fall4 |
| Akte 5: Braver Motor | https://simulationen.familiemueller.space/energie/oberstufe/Patentamt.html#fall5 |
| Akte 6: Aus 1 mach 5 | https://simulationen.familiemueller.space/energie/oberstufe/Patentamt.html#fall6 |
| Akte 7: Aus 1 mach 10 | https://simulationen.familiemueller.space/energie/oberstufe/Patentamt.html#fall7 |

Lehreransicht mit freier Aktenwahl, Lösungen, Herleitungen und Einsatzhinweisen: `Patentamt.html#lehrer`, einzelne Akte z. B. `Patentamt.html#fall4-lehrer`.

### Wurflabor

| Reiter | Direktlink |
|---|---|
| Senkrecht | https://simulationen.familiemueller.space/mechanik/oberstufe/Wurflabor.html#senkrecht |
| Waagerecht | https://simulationen.familiemueller.space/mechanik/oberstufe/Wurflabor.html#waagerecht |
| Schräg | https://simulationen.familiemueller.space/mechanik/oberstufe/Wurflabor.html#schraeg |
| Schräg: Weitsprung (Weitspringer mit Weitsprung-Werten) | https://simulationen.familiemueller.space/mechanik/oberstufe/Wurflabor.html#weitsprung |
| Früher gedacht | https://simulationen.familiemueller.space/mechanik/oberstufe/Wurflabor.html#frueher-gedacht |
| Zielwurf | https://simulationen.familiemueller.space/mechanik/oberstufe/Wurflabor.html#zielwurf |

**Einfachansicht für Lernende** (Probe im Wurflabor): nur Bild, ein bis zwei Regler, Arbeitsauftrag und die Tabelle der eigenen Würfe. Alles andere ist fest eingestellt und ausgeblendet. Muster: `#<reiter>-einfach`.

| Einfachansicht | Regler | Direktlink |
|---|---|---|
| Senkrecht: Wie hoch bei doppelter Geschwindigkeit? | Abwurfgeschwindigkeit | https://simulationen.familiemueller.space/mechanik/oberstufe/Wurflabor.html#senkrecht-einfach |
| Waagerecht: Welcher Ball ist zuerst unten? | Abwurfgeschwindigkeit | https://simulationen.familiemueller.space/mechanik/oberstufe/Wurflabor.html#waagerecht-einfach |
| Schräg: Bei welchem Winkel am weitesten? | Abwurfwinkel | https://simulationen.familiemueller.space/mechanik/oberstufe/Wurflabor.html#schraeg-einfach |
| Zielwurf: einmal flach, einmal steil treffen | Geschwindigkeit und Winkel | https://simulationen.familiemueller.space/mechanik/oberstufe/Wurflabor.html#zielwurf-einfach |

### Feldlabor

| Reiter | Direktlink |
|---|---|
| Ladungen | https://simulationen.familiemueller.space/elektrizitaet/oberstufe/Feldlabor.html#ladungen |
| Plattenkondensator | https://simulationen.familiemueller.space/elektrizitaet/oberstufe/Feldlabor.html#kondensator |

Lehreransicht mit Formeln: `-lehrer` anhängen, z. B. `Feldlabor.html#kondensator-lehrer`.

### Speicherlabor

| Reiter | Direktlink |
|---|---|
| Erforschen | https://simulationen.familiemueller.space/elektrizitaet/oberstufe/Speicherlabor.html#erforschen |
| Treppenhauslicht | https://simulationen.familiemueller.space/elektrizitaet/oberstufe/Speicherlabor.html#treppenhauslicht |

### Teilchen in Feldern

| Reiter | Direktlink |
|---|---|
| E-Feld | https://simulationen.familiemueller.space/elektrizitaet/oberstufe/Teilchen_in_Feldern.html#e-feld |
| Fadenstrahlrohr | https://simulationen.familiemueller.space/elektrizitaet/oberstufe/Teilchen_in_Feldern.html#fadenstrahlrohr |
| Wien-Filter | https://simulationen.familiemueller.space/elektrizitaet/oberstufe/Teilchen_in_Feldern.html#wien-filter |

Lehreransicht mit Formeln: `-lehrer` anhängen, z. B. `Teilchen_in_Feldern.html#fadenstrahlrohr-lehrer`.

### Magnetfeldlabor

| Reiter | Direktlink |
|---|---|
| Zwei Magnete | https://simulationen.familiemueller.space/magnetismus/oberstufe/Magnetfeldlabor.html#zwei-magnete |
| Versteckter Magnet | https://simulationen.familiemueller.space/magnetismus/oberstufe/Magnetfeldlabor.html#versteckter-magnet |

### Induktionslabor

| Reiter | Direktlink |
|---|---|
| Erforschen | https://simulationen.familiemueller.space/magnetismus/oberstufe/Induktionslabor.html#erforschen |
| Nachfahren | https://simulationen.familiemueller.space/magnetismus/oberstufe/Induktionslabor.html#nachfahren |

### Induktion entdecken

| Reiter | Direktlink |
|---|---|
| Magnet und Spule | https://simulationen.familiemueller.space/magnetismus/mittelstufe/Induktion_entdecken.html#magnet-und-spule |
| Generator | https://simulationen.familiemueller.space/magnetismus/mittelstufe/Induktion_entdecken.html#generator |

### Prisma-Labor

| Reiter | Direktlink |
|---|---|
| Weißes Licht | https://simulationen.familiemueller.space/optik/mittelstufe/Prisma_Labor.html#weisses-licht |
| Einfarbiges Licht | https://simulationen.familiemueller.space/optik/mittelstufe/Prisma_Labor.html#einfarbig |

### Beugungslabor

| Reiter | Direktlink |
|---|---|
| Einzelspalt | https://simulationen.familiemueller.space/optik/oberstufe/Beugungslabor.html#einzelspalt |
| Doppelspalt | https://simulationen.familiemueller.space/optik/oberstufe/Beugungslabor.html#doppelspalt |
| Gitter | https://simulationen.familiemueller.space/optik/oberstufe/Beugungslabor.html#gitter |
| Einzelspalt mit Herleitung | https://simulationen.familiemueller.space/optik/oberstufe/Beugungslabor.html#einzelspalt-herleitung |
| Doppelspalt mit Herleitung | https://simulationen.familiemueller.space/optik/oberstufe/Beugungslabor.html#doppelspalt-herleitung |
| Gitter mit Herleitung | https://simulationen.familiemueller.space/optik/oberstufe/Beugungslabor.html#gitter-herleitung |
