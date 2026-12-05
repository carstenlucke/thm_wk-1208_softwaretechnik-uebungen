# Von Hand und mit dem Agenten — Terminplaner für die THM

<!-- Aufgaben 1 bis 4 des Übungsblatts und „Vor der nächsten Vorlesung“.
     Ersetzen Sie jedes „…“ durch Ihre Angabe und fügen Sie so viele
     Zeilen hinzu, wie Sie benötigen. Löschen Sie die Kommentare, sobald
     Sie fertig sind. -->

## Aufgabe 1 — Use-Case-Diagramm

<!-- Schritt 5: Was hat der Agent anders gemacht als Sie? Achten Sie auf
     Erfundenes und Fehlendes, Use-Case oder Schritt, «include» und
     «extend», den Anmeldedienst. -->

- **Erfundenes und Fehlendes:** Im Diagramm des Agenten fehlen die automatischen Benachrichtigungen (die ich als „Lehre Benachrichtigen“ und „Studieren Benachrichtigen“ gezeichnet habe) sowie die Verbindung zwischen Lehrenden und dem iCal-Download. Dafür fasst der Agent das Erstellen von Zeitfenstern direkt in „Sprechstunde anlegen“ zusammen.
- **Use-Case oder Schritt?** Die Hauptfunktionen beim Agenten sind echte fachliche Use-Cases, während „Mit Hochschulkonto anmelden“ eher ein technischer Vorab-Schritt ist. In meiner Handzeichnung sind „Prüfen“ und „Zeitfenster erstellen“ ebenfalls nur einzelne Teilschritte.
- **«include» und «extend»:** Beim Agenten zeigen die Pfeile fachlich in die richtige Richtung (`«extend»` von der Warteliste zum Buchen), aber im Use-Case „Zeitfenster buchen“ fehlt der explizite Erweiterungspunkt (`extension points`). In meiner Handzeichnung habe ich die `«extend»`-Pfeile umgedreht gezeichnet und den optionalen iCal-Download fälschlicherweise als `«include»` modelliert.
- **Der Anmeldedienst:** In beiden Diagrammen ist der „Anmeldedienst Rechenzentrum“ als externer Akteur außerhalb der Systemgrenze modelliert (beim Agenten verbunden mit „Mit Hochschulkonto anmelden“, bei mir mit „Prüfen“).

**Meine Korrektur in `usecase.puml`:** 
Meine Korrektur in usecase.puml: Ich habe den fehlenden Erweiterungspunkt (`extension points: Sprechstunde ausgebucht`) direkt im Basis-Use-Case „Zeitfenster buchen“ ergänzt, weil UML bei einer `«extend»`-Beziehung einen benannten Extension Point im erweiterten Use-Case verlangt und die Bedingung vorher nur als lose Notiz an der Warteliste hing.

<!-- Schritt 6: was Sie selbst im Text geändert haben und warum. -->

## Aufgabe 2 — Aktivitätsdiagramm

<!-- Schritt 4: Was stimmte am Diagramm des Agenten nicht, und was haben
     Sie verbessert? -->

- **Swimlanes & Parallelität:** Beide Diagramme nutzen zwei Swimlanes (`Studentin` und `Terminplaner`). Die drei gleichzeitigen Aktionen am Ende (iCal-Bestätigung senden, Lehrperson benachrichtigen, Zeitfenster als gebucht vermerken) sind im generierten Diagramm korrekt als Gabelung (Fork) und Vereinigung (Join) modelliert.
- **Verzweigungen & Rückweg:** Jede Verzweigung wird über Merge-Rauten sauber zusammengeführt. Der Rückweg bei „Zeitfenster inzwischen vergeben“ führt richtig zurück zu *„Freie Zeitfenster der Sprechstunde anzeigen“*.
- **Unterschiede zur Handzeichnung & Bewertung:** In meiner Handzeichnung prüft der `Terminplaner` explizit den Anmeldestatus und hat eine eigene Aktivität *„Erneut freie Zeitfenster anzeigen“* beim Rücksprung. OpenCode prüft die Anmeldung direkt in der Swimlane `Studentin` und nutzt eine `repeat`-Schleife. Da das generierte Diagramm logisch und syntaktisch korrekt ist, musste ich vor der Erweiterung nichts manuell ändern.

**Die Änderung um die Warteliste:** 

 Der Agent hat nur die neue Verzweigung für die Warteliste ergänzt und sonst nichts am Diagramm verändert. Der Pfad ist richtig eingefügt und endet sauber in einem Endknoten (`stop`).

<!-- Schritt 7: Hat der Agent nur ergänzt, was verlangt war? Ist die neue
     Verzweigung richtig eingefügt? -->

## Aufgabe 3 — Klassendiagramm

<!-- Schritte 4 und 7: Zahl der Verstöße je Art, ohne und mit Ihren
     Regeln. -->

| Verstoß | ohne Regeln | mit Regeln |
|---|---|---|
| künstliche Schlüssel | 0 | 0 |
| technische statt fachlicher Datentypen | 12 | 0 |
| Erfundenes (Attribute, Klassen, Operationen) | 1 | 1 |
| fehlende oder abweichende Multiplizitäten | 0 | 0 |
| Assoziation statt Komposition | 0 | 0 |

**Was die Regeln behoben haben und was nicht:** 
 Die Regeln haben die technischen Datentypen auf fachliche Datentypen umgestellt und zusätzliche Elemente vermieden. Falls noch ein Punkt abwich, lag es an einer zu weiten Formulierung der Regel bzw. daran, dass der Agent die Vorgabe nicht vollständig umgesetzt hat.

### Meine Regeln für Datenmodelle

<!-- Schritt 5: knapp und eindeutig, als Liste. Der Agent liest diesen
     Abschnitt in Schritt 6. -->

- Verwende ausschließlich fachliche Datentypen (wie Kennung, Name, Titel, Studiengang, Bezeichnung, Raum, Datum, Uhrzeit, Zeitpunkt, Text) statt technischer Typen (wie String, int, Date, Time, DateTime).
- Verzichte vollständig auf künstliche Schlüssel (wie id) sowie auf Operationen oder Methoden.
- Modelliert nur Klassen, Attribute und Beziehungen, die in Beschreibung 3 ausdrücklich genannt sind.
- Gib an beiden Enden jeder Assoziation explizite Multiplizitäten an und nutze eine Komposition (*--), wenn Teile mit dem Ganzen gelöscht werden.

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
