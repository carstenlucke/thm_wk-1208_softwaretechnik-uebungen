# Klassendiagramm — Daten des Terminplaners

```mermaid
classDiagram
    class Person {
        <<abstract>>
    }
    class Hochschulkonto {
        +String kennung
        +String name
    }
    class Lehrperson {
        +String titel
    }
    class Studierende {
        +String studiengang
    }
    class Sprechstunde {
        +Datum datum
        +Uhrzeit beginn
        +Uhrzeit ende
        +String ort
    }
    class Zeitfenster
    class Buchung {
        +Zeitpunkt buchungszeitpunkt
        +String anliegen
    }
    class Sekretariat {
        +String bezeichnung
        +String raum
    }

    Person <|-- Lehrperson
    Person <|-- Studierende
    Person "1" -- "1" Hochschulkonto : hat
    Lehrperson "1" -- "0..*" Sprechstunde : bietet an
    Sprechstunde "1" *-- "1..*" Zeitfenster : besteht aus
    Zeitfenster "1" -- "0..1" Buchung : hat
    Studierende "1" -- "0..*" Buchung : tätigen
    Sekretariat "0..1" -- "1..*" Lehrperson : betreut
```
