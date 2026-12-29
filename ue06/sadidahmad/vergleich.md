# Von Hand und mit dem Agenten — Terminplaner für die THM

## Aufgabe 1 — Use-Case-Diagramm

- Der Agent hat zusätzliche Use-Cases wie „Warteliste“, „iCal-Download“ und „Benachrichtigungen“ angelegt, obwohl diese im beschriebenen Ablauf eher Bestandteile anderer Anwendungsfälle sind.
- Der Anmeldedienst des Rechenzentrums wurde als Akteur aufgenommen, die eigentliche Prüfung der Registrierung wurde aber nicht passend modelliert.
- Der Agent hat außerdem `include` direkt zwischen Use-Case und Anmeldedienst verwendet.

**Meine Korrektur in `usecase.puml`:** Ich habe die Use-Cases und Beziehungen so angepasst, dass nur die fachlich notwendigen Anwendungsfälle dargestellt werden und die Anmeldung über den Anmeldedienst berücksichtigt wird.

## Aufgabe 2 — Aktivitätsdiagramm

- Der ursprüngliche Ablauf musste so angepasst werden, dass nach der Auswahl eines bereits vergebenen Zeitfensters erneut freie Zeitfenster angezeigt werden.
- Die Verfügbarkeitsprüfung muss vor dem endgültigen Eintragen der Buchung erfolgen.
- Nach erfolgreicher Buchung müssen Bestätigung mit iCal-Datei, Benachrichtigung der Lehrperson und Markierung des Zeitfensters als gebucht parallel erfolgen.

**Die Änderung um die Warteliste:** Die Warteliste wurde nicht als zusätzlicher Ablauf in das Aktivitätsdiagramm aufgenommen, da sie in der beschriebenen Buchungslogik nicht als konkreter Prozessschritt ausgeführt wird.

## Aufgabe 3 — Klassendiagramm

| Verstoß | ohne Regeln | mit Regeln |
|---|---:|---:|
| künstliche Schlüssel | 0 | 0 |
| technische statt fachlicher Datentypen | 0 | 0 |
| Erfundenes (Attribute, Klassen, Operationen) | 0 | 0 |
| fehlende oder abweichende Multiplizitäten | 5 | 0 |
| Assoziation statt Komposition | 1 | 0 |

**Was die Regeln behoben haben und was nicht:** Die Regeln haben insbesondere die fachlichen Multiplizitäten und die Komposition zwischen Sprechstunde und Zeitfenstern verbessert. Außerdem wurde auf zusätzliche, nicht geforderte Elemente verzichtet.

### Meine Regeln für Datenmodelle

- Nur fachlich im Text geforderte Klassen, Attribute und Beziehungen verwenden.
- Keine künstlichen technischen Schlüssel hinzufügen.
- Fachliche Datentypen verwenden.
- Alle im Text genannten Multiplizitäten korrekt übernehmen.
- Wenn ein Objekt ohne sein übergeordnetes Objekt nicht existieren kann, Komposition verwenden.
- Keine zusätzlichen Attribute, Klassen oder Operationen erfinden.

## Aufgabe 4 — Zustandsdiagramm

| Abweichung laut Agent | Urteil | Begründung |
|---|---|---|
| Stornierung nur bis 2 Stunden vor Beginn | berechtigt | Die Beschreibung verlangt ausdrücklich eine Einschränkung der Stornierung. |
| Abgesagt, wahrgenommen und verfallen als Endzustände | berechtigt | Diese Zustände sind laut Aufgabenstellung terminal. |
| Gesperrtes Zeitfenster kann wieder freigegeben werden | berechtigt | Die Lehrperson darf ein freies Zeitfenster sperren und anschließend wieder freigeben. |

## Ein System, vier Sichten

### Was kommt mehrfach vor?

| Element | Use-Case | Aktivität | Klassen | Zustand |
|---|---|---|---|---|
| Student/in | Akteur | Studentin | Student | — |
| Lehrperson | Akteur | Lehrperson | Lehrperson | — |
| Sprechstunde | Use-Case-Bezug | Sprechstunde auswählen | Sprechstunde | — |
| Zeitfenster | — | Zeitfenster auswählen | Zeitfenster | frei, gebucht, gesperrt, ... |
| Buchung | Buchung stornieren/buchen | Buchung eintragen | Buchung | gebucht |
| Anmeldung | Anmeldedienst | Anmeldung mit Hochschulkonto | Person | — |

### Wo passt es nicht zusammen?

- Im Use-Case-Diagramm werden mehrere fachliche Vorgänge zusammengefasst, während das Aktivitätsdiagramm den konkreten Ablauf der Buchung zeigt.
- Das Klassendiagramm beschreibt die Datenstrukturen, während das Zustandsdiagramm die möglichen Zustände eines Zeitfensters beschreibt.
- Nicht jedes Element muss deshalb in allen vier Diagrammarten vorkommen.

### Aus „Zeitfenster“ wird „Termin“

**Stellen:** Das Wort „Termin“ wird im Buchungsablauf teilweise umgangssprachlich für die Buchung eines Zeitfensters verwendet. In den Datenmodellen wird dagegen konsequent zwischen `Zeitfenster` und `Buchung` unterschieden.