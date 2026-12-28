# Klassendiagramm — Terminplaner für die THM

Modelliert nach Beschreibung 3 („Die Daten des Terminplaners“) aus
[`../fall.md`](../fall.md).

```mermaid
classDiagram
    class Person {
        <<abstract>>
    }
    class Hochschulkonto {
        +kennung : String
        +name : String
    }
    class Lehrende {
        +titel : String
    }
    class Studierende {
        +studiengang : String
    }
    class Sekretariat {
        +bezeichnung : String
        +raum : String
    }
    class Sprechstunde {
        +datum : Date
        +beginn : Time
        +ende : Time
        +ort : String
    }
    class Zeitfenster
    class Buchung {
        +zeitpunkt : DateTime
        +anliegen : String
    }

    Person <|-- Lehrende
    Person <|-- Studierende

    Person "1" -- "1" Hochschulkonto : hat
    Lehrende "1" -- "0..*" Sprechstunde : bietet an
    Sprechstunde "1" *-- "1..*" Zeitfenster : besteht aus
    Zeitfenster "1" -- "0..1" Buchung : hat
    Studierende "1" -- "0..*" Buchung : bucht
    Sekretariat "0..1" -- "1..*" Lehrende : betreut
```

## Hinweise zur Modellierung

- **Vererbung:** `Lehrende` und `Studierende` sind Personen und erben von
  der abstrakten Klasse `Person`; sie ergänzen jeweils `titel` bzw.
  `studiengang`.
- **Hochschulkonto:** als eigene Klasse modelliert, weil Beschreibung 3 es
  ausdrücklich als eigenen Begriff mit `kennung` und `name` nennt. Die
  Beziehung ist eine Assoziation (1:1), keine Komposition, da keine
  Löschabhängigkeit beschrieben ist.
- **Komposition:** Nur `Zeitfenster` ist eine Komposition zu `Sprechstunde`,
  weil der Text sagt, dass es „mit ihr gelöscht“ wird. Eine Sprechstunde
  besteht aus mindestens einem Zeitfenster.
- **Buchung:** höchstens eine Buchung je Zeitfenster (0..1), jede Buchung
  gehört zu genau einer Studentin bzw. einem Studenten.
- **Sekretariat:** betreut mehrere Lehrende (1..*), jede Lehrperson wird von
  höchstens einem Sekretariat betreut (0..1).
- **Keine Attribute bei `Zeitfenster`:** Beschreibung 3 nennt für Zeitfenster
  keine eigenen Daten; Beginn und Ende ergeben sich aus der Sprechstunde.
