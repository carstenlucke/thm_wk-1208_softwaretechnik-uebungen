# Von Hand und mit dem Agenten — Terminplaner für die THM

<!-- Aufgaben 1 bis 4 des Übungsblatts und „Vor der nächsten Vorlesung“.
     Ersetzen Sie jedes „…“ durch Ihre Angabe und fügen Sie so viele
     Zeilen hinzu, wie Sie benötigen. Löschen Sie die Kommentare, sobald
     Sie fertig sind. -->

## Aufgabe 1 — Use-Case-Diagramm

<!-- Schritt 5: Was hat der Agent anders gemacht als Sie? Achten Sie auf
     Erfundenes und Fehlendes, Use-Case oder Schritt, «include» und
     «extend», den Anmeldedienst. -->

- Das Diagramm des Agenten weist dieselben vier Akteure auf wie meine Zeichnung. Die Use-Cases sowie die Beziehungen mit „include“ und „extend“ sind klarer dargestellt. Der Erweiterungspunkt für die ausgebuchte Sprechstunde im Agentendiagramm ist jedoch nicht explizit im erweiterten Use-Case angegeben.


Beim Use-Case „Zeitfenster buchen“ habe ich den Erweiterungspunkt „ausgebucht“ hinzugefügt. Auf diese Weise wird deutlicher, in welchem Fall die Wartelistenfunktion den Buchungsvorgang ergänzt.

<!-- Schritt 6: was Sie selbst im Text geändert haben und warum. -->

## Aufgabe 2 — Aktivitätsdiagramm

<!-- Schritt 4: Was stimmte am Diagramm des Agenten nicht, und was haben
     Sie verbessert? -->
- Wie meine Zeichnung umfasst auch das Diagramm des Agenten die beiden Bahnen „Studentin“ und „Terminplaner“. Die Verzweigungen und der Rückweg wurden vom Agenten in einem bereits reservierten Zeitfenster klarer dargestellt. Die drei gleichzeitig ablaufenden Aktionen sind ebenfalls deutlich durch Gabelung und Vereinigung erkennbar.

**Die Änderung um die Warteliste:** 
Der Agent hat eine neue Verzweigung hinzugefügt, die überprüft, ob noch ein Zeitfenster verfügbar ist. Ist kein Zeitfenster verfügbar, wird der Studentin die Warteliste angeboten. Bei Einwilligung wird sie auf die Warteliste eingetragen und der Vorgang mit `stop` beendet. Im Git-Diff sind die neuen Zeilen als Zugaben zu erkennen.

<!-- Schritt 7: Hat der Agent nur ergänzt, was verlangt war? Ist die neue
     Verzweigung richtig eingefügt? -->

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
