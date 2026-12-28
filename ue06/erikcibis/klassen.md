# UML-Klassendiagramm – Terminplaner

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

    class Student {
        +String studiengang
    }

    class Sprechstunde {
        +Date datum
        +Time beginn
        +Time ende
        +String ort
    }

    class Zeitfenster {
    }

    class Buchung {
        +DateTime buchungszeitpunkt
        +String anliegen
    }

    class Sekretariat {
        +String bezeichnung
        +String raum
    }

    Person <|-- Lehrperson
    Person <|-- Student
    Person "1" *-- "1" Hochschulkonto : hat
    Lehrperson "1" -- "0..*" Sprechstunde : bietet an
    Sprechstunde "1" *-- "1..*" Zeitfenster : besteht aus
    Zeitfenster "1" -- "0..1" Buchung : hat
    Student "1" -- "0..*" Buchung : tätigt
    Sekretariat "0..1" -- "1..*" Lehrperson : betreut
```
