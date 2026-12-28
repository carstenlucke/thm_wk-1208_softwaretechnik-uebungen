# Klassendiagramm nach Beschreibung 3 — Mermaid

Modelliert ausschließlich, was in Beschreibung 3 steht.

## Angewandte Regel

- **Technische Datentypen:** Jedes Attribut besitzt einen Datentyp, und dieser ist technisch (`String`, `Date`, `Time`, `DateTime`) statt fachlich (`Name`, `Datum`, `Uhrzeit`). Beispiel: `name : String`.

Daraus folgt für die Modellierung: Inhalte und Multiplizitäten stammen weiterhin nur aus dem Text; die Typen sind technisch.

```mermaid
classDiagram
    class Person {
        <<abstract>>
    }

    class Hochschulkonto {
        +kennung : String
        +name : String
    }

    class Lehrperson {
        +titel : String
    }

    class Studierender {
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

    Person <|-- Lehrperson
    Person <|-- Studierender

    Person "1" -- "1" Hochschulkonto : hat
    Lehrperson "1" -- "0..*" Sprechstunde : bietet an
    Sprechstunde "1" *-- "1..*" Zeitfenster : besteht aus
    Zeitfenster "1" -- "0..1" Buchung : hat
    Buchung "0..*" -- "1" Studierender : nennt
    Sekretariat "0..1" -- "0..*" Lehrperson : betreut
```
