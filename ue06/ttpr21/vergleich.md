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
| künstliche Schlüssel | 0 | 0|
| technische statt fachlicher Datentypen | 0 | 0 |
| Erfundenes (Attribute, Klassen, Operationen) | 0 | 0 |
| fehlende oder abweichende Multiplizitäten | 2 | 0 |
| Assoziation statt Komposition | 0 | 0|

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
| Zustand „gesperrt“ fehlt | berechtigt | Beschreibung 4: „sperren und wieder freigeben“ |
| Zustand „verfallen“ fehlt | berechtigt | Beschreibung 4: „ein freies oder gesperrtes verfällt“ |
| „buchbar“ statt „frei“ | berechtigt | Beschreibung 4 durchgehend „frei“ |
| „absagen“ nur aus „gebucht“ | berechtigt | Beschreibung 4: „frei, gebucht oder gesperrt“ |
| „(>=2h)“ in runden statt eckigen Klammern | berechtigt | UML-Guards stehen in eckigen Klammern [...], so auch im Übungsblatt |
| „lehrender sagt ab“ statt „absagen“ | nicht berechtigt | gleicher Vorgang, Akteur im Ereignisnamen ist in UML erlaubt |

## Ein System, vier Sichten

### Was kommt mehrfach vor?

| Element | Use-Case | Aktivität | Klassen | Zustand |
|---|---|---|---|---|
| Studierende | Akteur | Studentin | Studierende | — |
| Lehrperson | Akteur | Aktion „Lehrperson benachrichtigen“ | Lehrende | — |
| Sprechstunde | in „Sprechstunde anlegen“ und „Sprechstunde absagen“ | Sprechstunde auswählen | Sprechstunde | — |
| Zeitfenster | in „Zeitfenster buchen“ | Zeitfenster auswählen | Zeitfenster | frei, gebucht, gesperrt, abgesagt, wahrgenommen, verfallen |
| Buchung | „Zeitfenster buchen“, „Buchung stornieren“ | Buchen | Buchung | — |
| Anmeldung | Anmeldedienst | Anmeldung mit Hochschulkonto | — | — |

### Wo passt es nicht zusammen?

1. „Anmelden“: Im Use-Case-Diagramm ist es ein Use-Case mit «include» an „Zeitfenster buchen“, „Buchung stornieren“, „Sprechstunde anlegen“ und „Sprechstunde absagen“. Im Aktivitätsdiagramm gibt es nur die Aktion „Mit dem Hochschulkonto anmelden“. Der „Anmeldedienst (Rechenzentrum)“ ist im Use-Case-Diagramm ein Akteur und taucht im Aktivitätsdiagramm gar nicht auf.
2. Zwei Namen für dieselbe Rolle: „Lehrende“ (Akteur im Use-Case-Diagramm, Klasse im Klassendiagramm) und „Lehrperson“ (Aktion „Lehrperson benachrichtigen“ im Aktivitätsdiagramm).
3. Die Zustände haben keinen Ort im Klassendiagramm: Das Zustandsdiagramm modelliert sechs Zustände des Zeitfensters, aber die Klasse Zeitfenster hat keine Attribute. In welchem Zustand ein Zeitfenster ist, steht im Datenmodell nirgends.
4. Die Warteliste kommt als Use-Case („Auf Warteliste setzen“) und als Verzweigung im Aktivitätsdiagramm vor, hat aber im Klassendiagramm keinen Ort, weder als Klasse noch als Attribut.
5. iCal: Im Use-Case-Diagramm lädt die Studentin die iCal-Datei aktiv herunter („iCal-Datei herunterladen“). Im Aktivitätsdiagramm schickt der Terminplaner sie als Teil des Buchens an die Studentin. Das sind zwei verschiedene Formen desselben.

### Aus „Zeitfenster“ wird „Termin“

**Stellen:** 12 Stellen in 5 Dateien (4 davon mit Treffern):

| Datei | Stellen |
|---|---|
| `usecase.puml` | 1 („Zeitfenster buchen“) |
| `aktivitaet.puml` | 5 (anzeigen, „Noch freie Zeitfenster?“, auswählen, prüfen, vermerken) |
| `klassen.md` | 3 (Klasse + 2 Assoziationen) |
| `klassen-regeln.md` | 3 (Klasse + 2 Assoziationen) |
| `zustand.md` | 0 im Text, aber alle Zustände gehören zum Zeitfenster |
