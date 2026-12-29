# Von Hand und mit dem Agenten — Terminplaner für die THM

## Aufgabe 1 — Use-Case-Diagramm

- Der Agent hat „Mit Hochschulkonto anmelden“ als eigenen Use-Case angelegt und von allen anderen per «include» eingebunden. Anmelden ist aber kein eigenes Ziel der Nutzer, sondern eine Vorbedingung.
- Der Anmeldedienst hing deshalb nur am Use-Case „Anmelden“ statt an den Use-Cases, bei denen er wirklich gebraucht wird.
- Das Benachrichtigen (beim Absagen und Stornieren) stand nur in Notizen und fehlte als Use-Case.
- Die Warteliste als «extend» auf „Zeitfenster buchen“ war richtig, aber ohne Erweiterungspunkt.
- Erfunden hat der Agent nichts; Sekretariat und iCal-Download waren da.

**Meine Korrektur in `usecase.puml`:** „Anmelden“ entfernt und als Vorbedingung in eine Notiz geschrieben, den Anmeldedienst als sekundären Akteur direkt an die Use-Cases gehängt, „Beteiligte benachrichtigen“ als «include» von Absagen und Stornieren ergänzt und beim Buchen den Erweiterungspunkt „ausgebucht“ angegeben.

## Aufgabe 2 — Aktivitätsdiagramm

- Swimlanes, Schleife bei vergebenem Zeitfenster und die drei parallelen Aktionen (fork/join) waren richtig.
- Es fehlte der Abschluss: Laut Beschreibung ist die Buchung erst abgeschlossen, wenn alle drei Aktionen fertig sind. Ich habe nach dem Join „Buchung abschließen“ ergänzt.

**Die Änderung um die Warteliste:** Nach „Freie Zeitfenster anzeigen“ gibt es jetzt die Verzweigung „Sprechstunde ausgebucht?“. Bei ja entscheidet die Studentin, ob sie auf die Warteliste will; dann setzt der Terminplaner sie darauf und der Ablauf endet. Sonst blieb alles unverändert, es wurde nur das Verlangte ergänzt.

## Aufgabe 3 — Klassendiagramm

| Verstoß | ohne Regeln | mit Regeln |
|---|---|---|
| künstliche Schlüssel | 0 | 0 |
| technische statt fachlicher Datentypen | 12 (String, Date, Time, DateTime) | 0 |
| Erfundenes (Attribute, Klassen, Operationen) | 3 (Klasse Person, Zeitfenster.beginn, Zeitfenster.ende) | 0 |
| fehlende oder abweichende Multiplizitäten | 1 (Person 1–1 Hochschulkonto, steht nicht im Text) | 0 |
| Assoziation statt Komposition | 0 | 0 |

**Was die Regeln behoben haben und was nicht:** Die Regeln haben die technischen Datentypen und die erfundene Klasse Person entfernt; Lehrperson und Studierende sind jetzt direkt Spezialisierungen von Hochschulkonto, wie in der Beschreibung. Die Komposition Sprechstunde–Zeitfenster war schon ohne Regeln richtig. Nicht gelöst: Fachliche Typen wie „Kennung“ oder „Raum“ sind nirgends definiert, und das Zeitfenster hat jetzt gar keine Attribute mehr.

### Meine Regeln für Datenmodelle

- Keine künstlichen Schlüssel (`id`, `nr`), keine Operationen.
- Nur fachliche Datentypen (Datum, Uhrzeit, Zeitpunkt, Text, Kennung, Raum), nie String, int, Date.
- Nur Klassen und Attribute, die in der Beschreibung genannt sind; nichts dazuerfinden.
- An jeder Assoziation stehen Multiplizitäten an beiden Enden, so wie im Text.
- „Besteht aus … und wird mit gelöscht“ ist eine Komposition.
- „X ist ein Y mit zusätzlich …“ ist eine Generalisierung.

## Aufgabe 4 — Zustandsdiagramm

| Abweichung laut Agent | Urteil | Begründung |
|---|---|---|
| Wächter `[war gebucht]` am Entscheidungsknoten fragen einen schon verlassenen Zustand ab | berechtigt | Der Zustand selbst muss entscheiden; ich habe die Übergänge direkt aus gebucht, frei und gesperrt gezeichnet. |
| „Beginn erreicht“ nicht als Änderungsereignis gekennzeichnet | berechtigt | In UML schreibt man `when(…)`; geändert. |
| Wächter beim Stornieren lässt die genaue Grenze offen | nicht berechtigt | Die Beschreibung ist an dieser Stelle genauso offen, `[mind. 2 h vor Beginn]` gibt sie richtig wieder. |

## Ein System, vier Sichten

### Was kommt mehrfach vor?

| Element | Use-Case | Aktivität | Klassen | Zustand |
|---|---|---|---|---|
| Studierende | Akteur „Studierende“ | Swimlane „Studentin“ | Klasse Studierende | — |
| Lehrperson | Akteur „Lehrende“ | Aktion „Lehrperson benachrichtigen“ | Klasse Lehrperson | — |
| Zeitfenster | Use-Case „Zeitfenster buchen“ | Objekt in mehreren Aktionen | Klasse Zeitfenster | Objekt des ganzen Diagramms |
| Buchung | Use-Case „Buchung stornieren“ | Aktion „Buchung eintragen“ | Klasse Buchung | Zustand „gebucht“ |
| Warteliste | Use-Case „Auf Warteliste setzen“ | Aktion „Studentin auf Warteliste setzen“ | — | — |
| Sprechstunde absagen | Use-Case | — | — | Übergang „Sprechstunde absagen“ |

### Wo passt es nicht zusammen?

- Die Warteliste gibt es im Use-Case- und Aktivitätsdiagramm, aber nicht im Klassendiagramm.
- Der Akteur heißt „Lehrende“, die Klasse „Lehrperson“, die Swimlane „Studentin“, die Klasse „Studierende“.
- Im Zustandsdiagramm gibt es „gesperrt“, aber kein Use-Case „Zeitfenster sperren“.

### Aus „Zeitfenster“ wird „Termin“

**Stellen:** 15 in 5 Dateien
