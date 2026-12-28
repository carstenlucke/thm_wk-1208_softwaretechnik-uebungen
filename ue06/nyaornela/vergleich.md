# Von Hand und mit dem Agenten — Terminplaner für die THM

## Aufgabe 1 — Use-Case-Diagramm


- **Erfundenes und Fehlendes:** Im Diagramm des Agenten fehlen die automatischen Benachrichtigungen (die ich als „Lehre Benachrichtigen“ und „Studieren Benachrichtigen“ gezeichnet habe) sowie die Verbindung zwischen Lehrenden und dem iCal-Download. Dafür fasst der Agent das Erstellen von Zeitfenstern direkt in „Sprechstunde anlegen“ zusammen.
- **Use-Case oder Schritt?** Die Hauptfunktionen beim Agenten sind echte fachliche Use-Cases, während „Mit Hochschulkonto anmelden“ eher ein technischer Vorab-Schritt ist. In meiner Handzeichnung sind „Prüfen“ und „Zeitfenster erstellen“ ebenfalls nur einzelne Teilschritte.
- **«include» und «extend»:** Beim Agenten zeigen die Pfeile fachlich in die richtige Richtung (`«extend»` von der Warteliste zum Buchen), aber im Use-Case „Zeitfenster buchen“ fehlt der explizite Erweiterungspunkt (`extension points`). In meiner Handzeichnung habe ich die `«extend»`-Pfeile umgedreht gezeichnet und den optionalen iCal-Download fälschlicherweise als `«include»` modelliert.
- **Der Anmeldedienst:** In beiden Diagrammen ist der „Anmeldedienst Rechenzentrum“ als externer Akteur außerhalb der Systemgrenze modelliert (beim Agenten verbunden mit „Mit Hochschulkonto anmelden“, bei mir mit „Prüfen“).

**Meine Korrektur in `usecase.puml`:** 
 Ich habe den fehlenden Erweiterungspunkt (`extension points: Sprechstunde ausgebucht`) direkt im Basis-Use-Case „Zeitfenster buchen“ ergänzt, weil UML bei einer `«extend»`-Beziehung einen benannten Extension Point im erweiterten Use-Case verlangt und die Bedingung vorher nur als lose Notiz an der Warteliste hing.


## Aufgabe 2 — Aktivitätsdiagramm


- **Swimlanes & Parallelität:** Beide Diagramme nutzen zwei Swimlanes (`Studentin` und `Terminplaner`). Die drei gleichzeitigen Aktionen am Ende (iCal-Bestätigung senden, Lehrperson benachrichtigen, Zeitfenster als gebucht vermerken) sind im generierten Diagramm korrekt als Gabelung (Fork) und Vereinigung (Join) modelliert.
- **Verzweigungen & Rückweg:** Jede Verzweigung wird über Merge-Rauten sauber zusammengeführt. Der Rückweg bei „Zeitfenster inzwischen vergeben“ führt richtig zurück zu *„Freie Zeitfenster der Sprechstunde anzeigen“*.
- **Unterschiede zur Handzeichnung & Bewertung:** In meiner Handzeichnung prüft der `Terminplaner` explizit den Anmeldestatus und hat eine eigene Aktivität *„Erneut freie Zeitfenster anzeigen“* beim Rücksprung. OpenCode prüft die Anmeldung direkt in der Swimlane `Studentin` und nutzt eine `repeat`-Schleife. Da das generierte Diagramm logisch und syntaktisch korrekt ist, musste ich vor der Erweiterung nichts manuell ändern.

**Die Änderung um die Warteliste:** 

 Der Agent hat nur die neue Verzweigung für die Warteliste ergänzt und sonst nichts am Diagramm verändert. Der Pfad ist richtig eingefügt und endet sauber in einem Endknoten (`stop`).


## Aufgabe 3 — Klassendiagramm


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


- Verwende ausschließlich fachliche Datentypen (wie Kennung, Name, Titel, Studiengang, Bezeichnung, Raum, Datum, Uhrzeit, Zeitpunkt, Text) statt technischer Typen (wie String, int, Date, Time, DateTime).
- Verzichte vollständig auf künstliche Schlüssel (wie id) sowie auf Operationen oder Methoden.
- Modelliert nur Klassen, Attribute und Beziehungen, die in Beschreibung 3 ausdrücklich genannt sind.
- Gib an beiden Enden jeder Assoziation explizite Multiplizitäten an und nutze eine Komposition (*--), wenn Teile mit dem Ganzen gelöscht werden.

## Aufgabe 4 — Zustandsdiagramm


| Abweichung laut Agent | Urteil | Begründung |
|---|---|---|
| gebucht → wahrgenommen bei erreichtem Beginn fehlt (Punkte 16–20 bezogen auf leere Datei) | nicht berechtigt | Der Übergang gebucht --> wahrgenommen : Beginn erreicht ist in meinem Diagramm und meiner Handzeichnung bereits enthalten und wurde nur wegen der zuvor leeren Datei bemängelt |

## Ein System, vier Sichten


### Was kommt mehrfach vor?

| Element | Use-Case | Aktivität | Klassen | Zustand |
|---|---|---|---|---|
| Zeitfenster | — | — | Klasse `Zeitfenster` | Betrachtetes Objekt (`frei`, `gebucht`, `gesperrt`, `abgesagt`, `wahrgenommen`, `verfallen`) |
| Buchen | Use-Case | Aktion / Schritt | — | Übergang (`frei --> gebucht : Buchen`) |
| Stornieren / Storniert | Use-Case / Schritt | Aktion / Schritt | — | Übergang (`gebucht --> frei : Storniert`) |
| Sprechstunde absagen | — | Aktion / Schritt | — | Übergang (`--> abgesagt : Sprechstunde absagen`) |
| Studierende / Lehrende | Akteur | — | Klasse / Rolle | — |


### Wo passt es nicht zusammen?

- Das Zustandsdiagramm betrachtet den Lebenszyklus eines einzelnen Zeitfensters, während Use-Case- und Aktivitätsdiagramm stärker Akteure und Abläufe abbilden.
- Begriffe sind zwischen den Sichten nicht überall einheitlich (z. B. *Storniert* als Übergang im Zustandsdiagramm vs. *stornieren* im Ablauf/Use-Case, oder *Zeitfenster* vs. *Termin*).
- Einige Zustände und Übergänge des Zeitfensters (wie `gesperrt`, `verfallen` bzw. `gesperrt --> verfallen`) sind im Aktivitäts- und Klassendiagramm nicht als eigene Zustände oder Übergänge dargestellt.

### Aus „Zeitfenster“ wird „Termin“

**Stellen:** 3 in 2 Dateien
