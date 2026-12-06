# Klassendiagramm (Beschreibung 3)

```mermaid
classDiagram
    class Person {
        +kennung
        +name
    }
    class Lehrperson {
        +titel
    }
    class Student {
        +studiengang
    }
    class Sekretariat {
        +bezeichnung
        +raum
    }
    class Sprechstunde {
        +datum
        +beginn
        +ende
        +ort
    }
    class Zeitfenster {
    }
    class Buchung {
        +zeitpunkt
        +anliegen
    }

    Person <|-- Lehrperson
    Person <|-- Student

    Sekretariat "0..1" -- "0..*" Lehrperson : betreut
    Lehrperson "1" -- "0..*" Sprechstunde : bietet an
    Sprechstunde "1" *-- "1..*" Zeitfenster : besteht aus
    Zeitfenster "1" -- "0..1" Buchung : hat
    Student "1" -- "0..*" Buchung : bucht
```
