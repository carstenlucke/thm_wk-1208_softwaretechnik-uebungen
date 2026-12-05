# Klassendiagramm — Terminplaner

```mermaid
classDiagram
    class Person {
        <<abstract>>
    }

    class Hochschulkonto {
        +kennung : Kennung
        +name : Name
    }

    class Lehrperson {
        +titel : Titel
    }

    class Studierender {
        +studiengang : Studiengang
    }

    class Sekretariat {
        +bezeichnung : Bezeichnung
        +raum : Raum
    }

    class Sprechstunde {
        +datum : Datum
        +beginn : Uhrzeit
        +ende : Uhrzeit
        +ort : Ort
    }

    class Zeitfenster

    class Buchung {
        +zeitpunkt : Zeitpunkt
        +anliegen : Anliegen
    }

    Person <|-- Lehrperson
    Person <|-- Studierender

    Person "1" -- "1" Hochschulkonto : hat
    Lehrperson "1" -- "0..*" Sprechstunde : bietet an
    Sprechstunde "1" *-- "1..*" Zeitfenster : besteht aus
    Zeitfenster "1" -- "0..1" Buchung : hat
    Buchung "0..*" -- "1" Studierender : nennt
    Sekretariat "0..1" -- "1..*" Lehrperson : betreut
```
