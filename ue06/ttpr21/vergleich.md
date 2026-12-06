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

<!-- Schritte 4 und 7: Zahl der Verstöße je Art, ohne und mit Ihren
     Regeln. -->

| Verstoß | ohne Regeln | mit Regeln |
|---|---|---|
| künstliche Schlüssel | … | … |
| technische statt fachlicher Datentypen | … | … |
| Erfundenes (Attribute, Klassen, Operationen) | … | … |
| fehlende oder abweichende Multiplizitäten | … | … |
| Assoziation statt Komposition | … | … |

**Was die Regeln behoben haben und was nicht:** …

### Meine Regeln für Datenmodelle

<!-- Schritt 5: knapp und eindeutig, als Liste. Der Agent liest diesen
     Abschnitt in Schritt 6. -->

- …

## Aufgabe 4 — Zustandsdiagramm

<!-- Schritt 5: jede Abweichung, welche der Agent gemeldet hat, mit Ihrem
     Urteil (berechtigt / nicht berechtigt) und einem Satz Begründung. -->

| Abweichung laut Agent | Urteil | Begründung |
|---|---|---|
| … | … | … |

## Ein System, vier Sichten

<!-- Vor der nächsten Vorlesung. -->

### Was kommt mehrfach vor?

| Element | Use-Case | Aktivität | Klassen | Zustand |
|---|---|---|---|---|
| … | … | … | … | … |

<!-- Je Zelle: unter welchem Namen und in welcher Form das Element dort
     vorkommt (Akteur, Use-Case, Aktion, Klasse, Zustand …), oder „—“. -->

### Wo passt es nicht zusammen?

- …

### Aus „Zeitfenster“ wird „Termin“

**Stellen:** … in … Dateien
