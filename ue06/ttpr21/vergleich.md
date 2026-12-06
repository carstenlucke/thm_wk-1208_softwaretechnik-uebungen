# Von Hand und mit dem Agenten — Terminplaner für die THM

## Aufgabe 1 — Use-Case-Diagramm

- Der Agent hat nichts erfunden und sogar an Akteure gedacht, die ich vergessen habe.
- „iCal-Datei herunterladen“ hängt ohne Beziehung neben den anderen, nur mit
  Linie zur Studierenden. Ich hatte kurz ein «extend» an „Zeitfenster buchen“
  probiert, aber der Download ist jederzeit für eine bestehende Buchung möglich
  und kein Schritt während des Buchens — es bleibt ein eigenständiger Use-Case.
- In meiner Zeichnung ist „freie Termine prüfen“ ein eigener Use-Case; das ist
  aber nur ein Schritt im „Buchen“. Der Agent hat ihn richtig nicht als
  Use-Case modelliert.

**Meine Korrektur in `usecase.puml`:**
Den Erweiterungspunkt „ausgebucht“ habe ich von der Kantenbeschriftung in den
erweiterten Use-Case „Zeitfenster buchen“ verschoben, denn der Erweiterungspunkt
markiert die Stelle im Ablauf des erweiterten Use-Cases, an der der erweiternde
Use-Case „Auf Warteliste setzen“ andockt.

## Aufgabe 2 — Aktivitätsdiagramm

- zunächst gab es einen Syntaxfehler: |Studentin| war unter Start, aber PlantUML verlangt, dass die erste Bahn vor start definiert wird.
- eigentlich kein Fehler, aber der Agent hat keine [] genutzt bei Entscheidungen.
- das Diagramm hat sogar einiges was ich vergessen habe: Prüfen, ob das Zeitfenster noch frei ist und nach der Anmelde-Verzweigung laufen beide Wege in eine Raute zusammen, und vor „Freie Zeitfenster anzeigen“ sammelt eine Raute den normalen Ablauf und den Rückweg. Bei mir münden mehrere Kanten ohne Raute in dieselbe Aktion.
- Der Rückweg „nein“ führt an die richtige Stelle (zu „Freie Zeitfenster anzeigen“), und „zugleich“ ist als Gabelung mit Vereinigung gezeichnet. Hier stimmte der Agent.

**Die Änderung um die Warteliste:** 

 Der Agent hat nach „Freie Zeitfenster anzeigen“ eine Verzweigung eingefügt: Ist kein Zeitfenster mehr frei, bietet der Terminplaner die Warteliste an. Nimmt die Studentin an, wird sie auf die Warteliste gesetzt, und der Ablauf endet in einem Endknoten. `git diff` zeigt 10 neue Zeilen und sonst keine Umstellung. Eine Annahme hat der Agent selbst ergänzt: Lehnt die Studentin ab, endet der Ablauf ebenfalls. Der Auftrag sagt dazu nichts. Außerdem liegt die Entscheidung „Warteliste annehmen?“ in der Bahn des Terminplaners, obwohl die Studentin sie trifft.

## Aufgabe 3 — Klassendiagramm

| Verstoß | ohne Regeln | mit Regeln |
|---|---|---|
| künstliche Schlüssel | 0 | … |
| technische statt fachlicher Datentypen | 0 | … |
| Erfundenes (Attribute, Klassen, Operationen) | 0 | … |
| fehlende oder abweichende Multiplizitäten | 2 | … |
| Assoziation statt Komposition | 0 | … |

**Was die Regeln behoben haben und was nicht:** 

 1. Keine Sichtbarkeitszeichen mehr (+ entfernt) — Regel 5.
2. Attributnamen in den Begriffen der Beschreibung (Kennung, Name, Titel, … statt kennung, name, …) — Regel 2.
3. Zwei vertauschte Multiplizitäten korrigiert:
- Zeitfenster "1" -- "0..1" Buchung (vorher Zeitfenster "0..1" -- "1" Buchung — „höchstens eine Buchung“ steht am Zeitfenster-Ende)
- Sekretariat "0..1" -- "1..*" Lehrende (vorher Sekretariat "1..*" -- "0..1" Lehrende — „höchstens eines“ am Sekretariat-Ende, „mehrere“ am Lehrende-Ende)
4. Assoziations-Labels nur aus Beschreibung 3: bietet an, besteht aus, nennt, betreut; Zeitfenster–Buchung ohne Label, weil die Beschreibung dort keinen Begriff nennt.

### Meine Regeln für Datenmodelle

- Modelliere nur Klassen, Attribute und Beziehungen, die in der Beschreibung stehen. Wo sie etwas offenlässt, ergänze nichts, sondern frage nach.
- Verwende die Begriffe der Beschreibung für Klassen, Attribute und Assoziationen (z. B. „Zeitfenster“, „bietet an“, „betreut“).
- Verwende keine künstlichen Schlüssel wie `id`. Ein Attribut ist nur dann ein Schlüssel, wenn die Beschreibung es nennt.
- Gib jedem Attribut einen fachlichen Datentyp (z. B. `Kennung`, `Uhrzeit`, `Raum`), nie einen technischen wie `string`, `int` oder `date`.
- Schreibe keine Operationen und keine Sichtbarkeitszeichen (`+`, `-`) in das Datenmodell.
- Gib jeder Assoziation an beiden Enden eine Multiplizität. Die Zahl steht an dem Ende, dessen Klasse sie zählt: Bei `A "x" -- "y" B` zählt `x` die A je B und `y` die B je A. Lies jede Multiplizität zur Probe als Satz in beide Richtungen.
- Verwende eine Komposition (`*--`), wenn ein Teil laut Beschreibung mit dem Ganzen gelöscht wird. Alle anderen Beziehungen sind einfache Assoziationen.
- Verwende eine Generalisierung (`<|--`) für gemeinsame Attribute mehrerer Klassen. Die Unterklassen führen die Attribute der Oberklasse nicht erneut auf.

## Aufgabe 4 — Zustandsdiagramm


| Abweichung laut Agent | Urteil | Begründung |
|---|---|---|
| … | … | … |

## Ein System, vier Sichten

<!-- Vor der nächsten Vorlesung. -->

### Was kommt mehrfach vor?

| Element | Use-Case | Aktivität | Klassen | Zustand |
|---|---|---|---|---|
| Studierende | Akteur | Studentin | Studierende | — |
| Lehrperson | Akteur |  — | Lehrperson | — |
| Sprechstunde | Use-Case-Feld | Sprechstunde auswählen | Sprechstunde | — |
| Zeitfenster | — | Zeitfenster auswählen | Zeitfenster | gebucht, gesperrt, abgesagt |
| Buchung | Buchung buchen/stornieren/absagen | Buchen | Buchung | Buchung |
| Anmeldung | Anmeldedienst | Anmeldung mit Hochschulkonto | Konto | — |

### Wo passt es nicht zusammen?

- 

### Aus „Zeitfenster“ wird „Termin“

**Stellen:** … in … Dateien
