# Von Hand und mit dem Agenten — Terminplaner für die THM

<!-- Aufgaben 1 bis 4 des Übungsblatts und „Vor der nächsten Vorlesung“.
     Ersetzen Sie jedes „…“ durch Ihre Angabe und fügen Sie so viele
     Zeilen hinzu, wie Sie benötigen. Löschen Sie die Kommentare, sobald
     Sie fertig sind. -->

## Aufgabe 1 — Use-Case-Diagramm

<!-- Schritt 5: Was hat der Agent anders gemacht als Sie? Achten Sie auf
     Erfundenes und Fehlendes, Use-Case oder Schritt, «include» und
     «extend», den Anmeldedienst. -->

- Mein handgezeichnetes Diagramm enthält vier Akteure: Lehrende, Sekretariat, Studierende und den Anmeldedienst.
- Beide Diagramme enthalten die wichtigsten Use Cases wie Sprechstunde anlegen, buchen, stornieren und absagen.
- OpenCode hat die beiden Benachrichtigungs-Use-Cases nicht berücksichtigt.
- In meinem Diagramm gibt es die Use Cases „Lehrperson benachrichtigen“ und „Gebuchte Personen benachrichtigen“.
- Beide Diagramme enthalten die Anmeldung über das Hochschulkonto.
- Die Warteliste ist eine optionale Erweiterung, wenn alle Zeitfenster ausgebucht sind. Deshalb ist `extend` sinnvoll.
- Das PlantUML-Diagramm von OpenCode ist übersichtlicher, aber mein Diagramm enthält mehr Details.

**Meine Korrektur in `usecase.puml`:** …

Ich habe die beiden fehlenden Benachrichtigungs-Use-Cases ergänzt.
Außerdem habe ich die Extend-Beziehung zwischen „Auf Warteliste setzen“
und „Sprechstunde buchen“ hinzugefügt.

## Aufgabe 2 — Aktivitätsdiagramm

<!-- Schritt 4: Was stimmte am Diagramm des Agenten nicht, und was haben
     Sie verbessert? -->

- OpenCode hat die drei Aktionen zunächst nacheinander statt gleichzeitig dargestellt.
- Ich habe erkannt, dass eine Gabelung (Fork) und eine Vereinigung (Join) notwendig sind.
- OpenCode hat die drei parallelen Aktionen mit `fork`, `fork again` und `end fork` ergänzt.
- Der Rückweg bei einem bereits vergebenen Zeitfenster führt zurück zur Auswahl eines neuen Zeitfensters.
- Die unnötige Entscheidung „Buchung abgeschlossen?“ wurde entfernt.
- Mit `git diff` konnte ich sehen, welche Zeilen hinzugefügt und welche entfernt wurden.

**Die Änderung um die Warteliste:** …

<!-- Schritt 7: Hat der Agent nur ergänzt, was verlangt war? Ist die neue
     Verzweigung richtig eingefügt? -->
- OpenCode hat die Wartelisten-Erweiterung ergänzt.
- Wenn keine freien Zeitfenster mehr vorhanden sind, bietet der Terminplaner der Studentin die Warteliste an.
- Wenn die Studentin zustimmt, wird sie auf die Warteliste gesetzt und der Ablauf endet.
- Wenn sie ablehnt, endet der Ablauf ebenfalls.
- Mit `git diff` konnte ich sehen, welche Änderungen OpenCode am Aktivitätsdiagramm vorgenommen hat.
- Ich habe die Bedingung für die Warteliste angepasst, damit sie nur angeboten wird, wenn keine freien Zeitfenster mehr vorhanden sind.
## Aufgabe 3 — Klassendiagramm

<!-- Schritte 4 und 7: Zahl der Verstöße je Art, ohne und mit Ihren
     Regeln. -->

| Verstoß | ohne Regeln | mit Regeln |
|---|---|---|
| künstliche Schlüssel | 0 | 0 |
| technische statt fachlicher Datentypen | 14 | 0 |
| Erfundenes (Attribute, Klassen, Operationen) | 0 | 0 |
| fehlende oder abweichende Multiplizitäten | 2 | 2 |
| Assoziation statt Komposition | 0 | 0 |

**Was die Regeln behoben haben und was nicht:** 
- Die Regeln haben die technischen Datentypen durch fachliche Datentypen ersetzt.
- Es wurden keine künstlichen Schlüssel oder zusätzlichen Attribute hinzugefügt.
- Die Generalisierung und Komposition wurden korrekt dargestellt.
- Die Multiplizitäten der Beziehung zwischen Sekretariat und Lehrenden waren weiterhin falsch.
- Die Regel für Multiplizitäten wurde also nicht vollständig befolgt.
### Meine Regeln für Datenmodelle

<!-- Schritt 5: knapp und eindeutig, als Liste. Der Agent liest diesen
     Abschnitt in Schritt 6. -->

- Verwende nur Klassen, die in der Beschreibung genannt werden.
- Verwende nur Attribute, die in der Beschreibung genannt werden.
- Verwende fachliche Datentypen statt technischer Typen wie String oder DateTime.
- Füge keine künstlichen Schlüssel wie id hinzu.
- Gib bei jeder Assoziation die korrekten Multiplizitäten an beiden Enden an.
- Verwende eine Komposition, wenn Teile mit dem Ganzen gelöscht werden.
- Verwende Generalisierung für gemeinsame Eigenschaften mehrerer Klassen.
- Füge keine Operationen hinzu.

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
