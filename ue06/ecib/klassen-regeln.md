# UML-Klassendiagramm – Terminplaner

```mermaid
classDiagram
    class Person {
        <<abstract>>
    }

    class Hochschulkonto {
        kennung
        name
    }

    class Lehrperson {
        titel
    }

    class Student {
        studiengang
    }

    class Sprechstunde {
        datum
        beginn
        ende
        ort
    }

    class Zeitfenster

    class Buchung {
        buchungszeitpunkt
        anliegen
    }

    class Sekretariat {
        bezeichnung
        raum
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
