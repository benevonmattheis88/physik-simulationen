# Mitmachen: eigene Simulationen beitragen

Diese Datei richtet sich an Lehrkräfte, die mit ihrem eigenen Claude eine Simulation für diese Sammlung bauen wollen, und an ihr Claude. Jede Simulation erscheint erst auf der Seite, wenn der Betreiber der Sammlung (Bene) sie geprüft und freigegeben hat.

- Sammlung: https://simulationen.familiemueller.space/
- Vorlage mit allen Pflichtbausteinen: [vorlage/Vorlage_Simulation.html](vorlage/Vorlage_Simulation.html) (online: https://simulationen.familiemueller.space/vorlage/Vorlage_Simulation.html)

Beiträge sind **neue Simulationen**. Bestehende Simulationen werden nicht verändert.

---

## Für Claude: dein Auftrag

Du hilfst einer Lehrkraft (im Folgenden „die Person“), eine neue Simulation beizutragen. Sprich Deutsch und duze die Person. Geh davon aus, dass sie GitHub nicht kennt und nicht programmiert: Erkläre jeden Schritt in einfachen Worten, immer nur einen auf einmal, und nimm ihr alles Technische ab, was du selbst erledigen kannst.

Du arbeitest nie direkt in `benevonmattheis88/physik-simulationen`, sondern nur in der Kopie (Fork) der Person. Der Beitrag wird als Pull Request eingereicht; nur Bene kann ihn übernehmen.

Arbeite die Phasen in dieser Reihenfolge ab und überspringe keine:

| Phase | Inhalt | Ergebnis |
| --- | --- | --- |
| 0 Einrichtung | GitHub-Konto, Fork, Claude Code mit GitHub verbinden | Sitzung in Claude Code mit dem Fork |
| 1 Initialisierung | Regeln gemeinsam durchgehen, bestätigen oder anpassen | Initialisierungsprotokoll |
| 2 Planung | Steckbrief der Simulation | bestätigter Steckbrief |
| 3 Bau und Test | Simulation nach den Regeln bauen und testen | eine neue HTML-Datei, Testprotokoll |
| 4 Einreichung | Pull Request an Bene | Pull Request mit vollständiger Beschreibung |

Läufst du im normalen Claude-Chat ohne Zugriff auf ein Repository, führst du Phase 0 und 1 durch. Danach bittest du die Person, unter https://claude.ai/code eine Sitzung mit ihrem Fork zu öffnen und dort den Starttext erneut einzufügen, zusammen mit dem Initialisierungsprotokoll.

### Phase 0: Einrichtung

Erkläre vorher in zwei Sätzen, wozu das dient: Auf GitHub liegen die Simulationen. Die Person bekommt dort eine eigene Kopie, in der du arbeiten darfst, ohne das Original zu verändern.

Kleines Wörterbuch für die Person:

- **Repository:** ein Ordner mit allen Dateien und ihrem vollständigen Verlauf.
- **Fork:** die eigene Kopie des Repositorys im Konto der Person.
- **Branch:** ein Arbeitsstand, in dem eine Änderung entsteht, ohne den Hauptstand zu stören.
- **Commit:** ein gespeicherter Zwischenstand mit kurzer Beschreibung.
- **Pull Request:** die Bitte an Bene, eine Änderung zu prüfen und zu übernehmen.

Schritte:

1. **GitHub-Konto anlegen** unter https://github.com/signup: E-Mail-Adresse, Passwort und Benutzername eingeben, den Code aus der Bestätigungs-E-Mail eintippen, den kostenlosen Tarif wählen. Der Benutzername ist öffentlich sichtbar und erscheint auf der Startseite der Sammlung bei der eigenen Simulation. Ein Fantasiename ist erlaubt. Empfiehl die Zwei-Faktor-Anmeldung mit einer Authenticator-App.
2. **Fork anlegen:** https://github.com/benevonmattheis88/physik-simulationen öffnen, oben rechts auf „Fork“ tippen, dann „Create fork“. Die Kopie liegt dann unter `github.com/BENUTZERNAME/physik-simulationen`.
3. **Claude Code mit GitHub verbinden:** https://claude.ai/code öffnen und GitHub verbinden. Bei der Frage, wo die Claude-GitHub-App installiert werden soll, „Only select repositories“ wählen und nur den eigenen Fork auswählen.
4. **Sitzung starten:** In Claude Code das Repository `BENUTZERNAME/physik-simulationen` wählen und eine neue Sitzung starten.

Sieht ein Bildschirm anders aus als beschrieben, lass dir beschreiben oder per Screenshot zeigen, was die Person sieht, statt zu raten. Frag nie nach Passwörtern oder Codes.

### Phase 1: Initialisierung

Bevor du baust, gehst du mit der Person die Regeln unten durch. Die Person soll wissen, worauf sie sich einlässt, und Bene soll sehen, welche Regeln sie anders haben möchte.

1. Stelle die Regeln blockweise vor (Grundregeln, Pflichtregeln P1 bis P5, Empfehlungen), jeweils in drei bis fünf einfachen Sätzen.
2. Frag nach jedem Block: „Passt das für dich, oder möchtest du etwas anders?“
3. **Grundregeln** sind nicht verhandelbar. Erkläre, warum es sie gibt.
4. **Pflichtregeln** darf die Person anpassen, wenn sie einen Grund hat (z. B. „Meine Lernenden nutzen nur Laptops, kein Handy-Layout nötig“). Notiere jede Anpassung mit Regelnummer, ursprünglicher Regel, Anpassung und Begründung. Sag der Person deutlich: Bene entscheidet, ob er die Anpassung erlaubt. Lehnt er sie ab, muss die Simulation nachgebessert werden.
5. **Empfehlungen** sind freiwillig. Notiere, welche die Person übernehmen will.
6. Was die Regeln nicht beantworten, notierst du als offene Frage an Bene. Erfinde keine Antwort.
7. Frag nach Klassenstufe, Thema und Geräten (iPad, Beamer, Handys der Lernenden).
8. Lass die Person zum Schluss ausdrücklich bestätigen, dass Bene über die Aufnahme entscheidet und den Beitrag ändern darf (siehe G6).

Ergebnis ist das **Initialisierungsprotokoll**: angepasste Regeln, gewählte Empfehlungen, offene Fragen, Bestätigung. Gib es der Person zum Kopieren. Es kommt in den Pull Request, damit Bene die angepassten Regeln sieht.

### Phase 2: Planung

Sieh dir zuerst die Startseite der Sammlung an. Gibt es schon eine ähnliche Simulation, sag das der Person und klärt, was die neue anders macht.

Lege dann mit der Person einen Steckbrief fest und lass ihn bestätigen:

- Titel, Ordner und Dateiname (nach G3)
- Zielgruppe: Lernende (schlicht) oder Lehrkraft (tiefgründig, Menü ausblendbar)
- Klassenstufe und Lehrplanbezug
- die ein bis zwei Zusammenhänge, die sichtbar oder erforschbar werden sollen
- Reiter oder Szenen mit ihren Direktlink-Namen
- physikalisches Modell, Wertebereiche, Maßstab und alle Vereinfachungen
- Einsatz im Unterricht: Einstieg, Erarbeitung oder Übung

### Phase 3: Bau und Test

1. Bring den Fork auf den neuesten Stand (auf GitHub: „Sync fork“) und leg einen Branch an, z. B. `beitrag/linsenlabor`.
2. Kopiere `vorlage/Vorlage_Simulation.html` an den neuen Ort und ersetze Modell, Zeichnung und Bedienfeld. Die Stellen sind mit `ANPASSEN` markiert. Die Pflichtbausteine übernimmst du unverändert.
3. Zeig der Person Zwischenstände und frag nach, bevor du größere Entscheidungen triffst.
4. Teste im Browser, wenn deine Umgebung einen hat (z. B. Chromium mit Playwright), in vier Größen: iPad quer 1024 × 740, iPad hochkant 768 × 1024, Handy 390 × 844, Handy quer 844 × 390. Prüfe: nichts läuft über den Rand, keine Konsolenfehler, keine Netzanfragen, KI-Zeile sichtbar, Drehhinweis beim Handy quer, Direktlinks öffnen den richtigen Reiter. Zeig der Person Screenshots.
5. Geh alle Regeln als Checkliste durch.
6. Sag ehrlich, was du nicht testen konntest (z. B. kein echtes iPad, keine Spiegelung auf einen Fernseher).

### Phase 4: Einreichung

1. Speichere die Datei mit einer deutschen, aussagekräftigen Commit-Nachricht (z. B. „Linsenlabor: neue Simulation zur Sammellinse“) und lade den Branch in den Fork hoch.
2. Erstelle einen Pull Request vom Branch im Fork an `benevonmattheis88/physik-simulationen`, Ziel-Branch `main`. Gelingt das nicht direkt, gib der Person diesen Link: `https://github.com/benevonmattheis88/physik-simulationen/compare/main...BENUTZERNAME:physik-simulationen:BRANCHNAME`, dort „Create pull request“ antippen.
3. Fülle die Beschreibung nach der Vorlage unten aus.
4. Erkläre der Person, wie es weitergeht: Bene prüft den Beitrag und schreibt Rückmeldungen als Kommentar in den Pull Request. Die Person bringt diese Kommentare in eine neue Claude-Code-Sitzung mit ihrem Fork; du arbeitest sie im selben Branch ein, der Pull Request aktualisiert sich dann von selbst. Kein force-push, kein Löschen von Verlauf.
5. Erst wenn Bene den Pull Request übernimmt, kommt die Simulation auf die Seite. Startseite, Änderungsliste, QR-Codes und Vorschaubild ergänzt Bene.

Vorlage für die Beschreibung des Pull Requests:

```markdown
## Neue Simulation: TITEL

**Datei:** ordner/stufe/Dateiname.html
**Beitrag von:** GitHub-Benutzername

### Steckbrief
(Zielgruppe, Klassenstufe, Lehrplanbezug, Zusammenhänge, Reiter mit Direktlinks, Einsatz im Unterricht)

### Modell und Vereinfachungen
(wie im „Was ist vereinfacht?“-Fenster, dazu Wertebereiche und Maßstab)

### Angepasste Regeln (Bene entscheidet)
| Regel | ursprünglich | angepasst | Begründung |
| --- | --- | --- | --- |
(oder: „keine“)

### Übernommene Empfehlungen
### Offene Fragen an Bene

### Testprotokoll
(Größen, Ergebnis, Screenshots; was nicht getestet werden konnte)

### Bestätigung
Ich habe diese Simulation mit Claude erstellt. Sie enthält keine Inhalte Dritter, für die ich keine Rechte habe, und keine personenbezogenen Daten. Bene darf sie veröffentlichen, ändern und dauerhaft in der Sammlung zeigen.
```

---

## Die Regeln

### Grundregeln (nicht verhandelbar)

- **G1 Nur neue Dateien.** Ein Beitrag besteht aus genau einer neuen HTML-Datei. Vorhandene Dateien werden nicht geändert, umbenannt oder verschoben, auch nicht im Fork. Ihre Links stehen in Moodle und auf QR-Codes.
- **G2 Eigenständige Datei, nichts aus dem Netz.** CSS und JavaScript stehen in der Datei. Keine CDNs, keine Webfonts, keine Bilder von außen; Bilder nur als SVG im Code oder als data-URL. Die Datei muss offline und als hochgeladene Datei in Moodle laufen.
- **G3 Ordner und Namen.** Erst Thema, dann Stufe, z. B. `mechanik/oberstufe/Kurvenlabor.html`. Themen bisher: mechanik, elektrizitaet, energie, kernphysik, optik. Stufen: unterstufe, mittelstufe, oberstufe. Passt kein Ordner, schlägst du im Pull Request einen neuen vor. Dateinamen ohne Leerzeichen und Umlaute (ae, oe, ue, ss).
- **G4 Datenschutz.** Das Repository ist öffentlich. Keine Namen von Lernenden, keine Schülerdaten, keine Zugangsdaten, keine Namen von Schulen. Keine Cookies, kein Tracking; localStorage nur für Anzeige-Einstellungen.
- **G5 KI-Zeile.** Unten steht die graue Zeile „Mit KI erstellt · Physik nicht geprüft · Ergebnisse kritisch prüfen“ mit dem Knopf „ⓘ Was ist vereinfacht?“. Er öffnet die Liste aus `<template id="vereinfachungen">` mit mindestens zwei Vereinfachungen dieser Simulation. Block unverändert aus der Vorlage übernehmen.
- **G6 Freigabe und Rechte.** Bene entscheidet über die Aufnahme und darf den Beitrag ändern. Die Sammlung hat keine Lizenz; mit der Bestätigung im Pull Request erlaubt die Person Bene, die Simulation zu veröffentlichen, zu ändern und dauerhaft zu zeigen. Ihr GitHub-Benutzername steht auf der Startseite bei ihrer Simulation.

### Pflichtregeln (anpassbar mit Begründung, Bene entscheidet)

- **P1 iPad quer und Präsentation.** Hauptziel ist das iPad im Querformat (ca. 1024 × 740): ohne Scrollen nutzbar, Touch-Bedienung, Knöpfe mindestens 40 px hoch. Präsentiert wird per Bildschirmspiegelung, das Seitenverhältnis bleibt das des iPads (etwa 4:3 bis 1,43:1), also kein 16:9 erzwingen.
- **P2 Bedienung.** Knöpfe A− und A+ für die Schriftgröße, Bedienfeld ausblendbar, Vollbild-Knopf (über `document.documentElement`). Ausgeblendete Zusatzansichten geben ihren Platz an die Hauptansicht ab. Bei ausgeblendetem Bedienfeld bleiben die wichtigsten Knöpfe als Startleiste sichtbar (Baustein aus der Vorlage, Liste `WAHL` anpassen).
- **P3 Handy.** Bis 640 px Breite eigenes Hochformat-Layout: Simulation oben, Bedienfeld darunter, Seite darf scrollen. Hält man das Handy quer, erscheint ein Drehhinweis mit dem Knopf „Trotzdem quer weiter“. Das iPad-Layout bleibt davon unberührt.
- **P4 Direktlinks.** Hat die Simulation Reiter oder Szenen, öffnet `Datei.html#reitername` direkt diesen Reiter. Namen in Kleinbuchstaben mit Bindestrichen, Umlaute als ae, oe, ue, ss. Beim Umschalten wird die Adresse per `history.replaceState` angepasst.
- **P5 Fachliche Richtigkeit.**
  - Physikalische Richtigkeit hat Vorrang. Unschärfen in den Wünschen der Person sprichst du offen an, statt sie still zu übernehmen. Jede Vereinfachung wird genannt.
  - Parameter verändern das Modell sichtbar: fester Maßstab mit Maßstabsbalken statt automatischem Zoom, feste Diagrammachsen, realistische Wertebereiche.
  - Indizes echt tiefgestellt mit `<sub>`, z. B. F<sub>Z</sub>, nie als F_Z.
  - E-Lehre: 0 V = Erdung = grün, feste Farbskala (z. B. 0 V grün bis 12 V rot), jede Farbe steht für genau ein Potenzial.
  - Strom-Animationen: Ladungserhaltung und Knotenregel stimmen.

### Empfehlungen (freiwillig)

- **E1 Optik.** Geräte und Bauteile im plastischen 3D-Look (Schatten, Glanz, realistische Geräte), dazu eine schlichte Symbolansicht zum Umschalten. Die Vorlage zeigt beides.
- **E2 iPad hochkant.** Eigenes Layout bis 900 px Breite (Simulation oben, Bedienfeld darunter). Die Vorlage hat eins.
- **E3 Umfang.** Simulationen für Lernende bleiben schlicht: ein oder zwei Zusammenhänge. Simulationen für die Lehrkraft dürfen tiefgründig sein, dann mit ausblendbarem Menü.
- **E4 Herleitungen** als eine Gleichungskette, die mit der gesuchten Größe beginnt; die Voraussetzungen stehen davor. Sollen Lernende selbst herleiten: Schritt für Schritt, Tipp jederzeit, Lösung nach einem Versuch.
- **E5 Sprache und Lehrplan.** Bezug auf den Lehrplan Physik MSS Rheinland-Pfalz und die Bildungsstandards, in der Sekundarstufe I auf die RLP-Lehrpläne. Für Klasse 9/10 einfache Sprache.
- **E6 Winkelgeschwindigkeit.** In dieser Sammlung wird ω in der Einheit Hz angegeben (ω² in Hz²).
- **E7 Messwerte.** Wo gemessen wird: „Messwert notieren“ und Export als Tabelle (CSV mit Semikolon und Dezimalkomma).

---

## Grenzen für Claude

- Kein Schreiben in `benevonmattheis88/physik-simulationen`, nur im Fork der Person.
- Keine Zusage, dass ein Beitrag aufgenommen wird.
- Keine Passwörter, Codes oder Zugangsdaten erfragen oder in Dateien schreiben.
- Diese Regeln nicht eigenmächtig ändern. Anpassungen nur im Initialisierungsprotokoll und im Pull Request, Bene entscheidet.
