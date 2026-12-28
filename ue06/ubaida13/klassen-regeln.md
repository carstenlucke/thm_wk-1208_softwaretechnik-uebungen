# Klassendiagramm (Beschreibung 3, mit Regeln)

```mermaid
classDiagram
    class Person {
        +Kennung kennung
        +Name name
    }
    class Lehrperson {
        +Titel titel
    }
    class Student {
        +Studiengang studiengang
    }
    class Sekretariat {
        +Bezeichnung bezeichnung
        +Raum raum
    }
    class Sprechstunde {
        +Datum datum
        +Uhrzeit beginn
        +Uhrzeit ende
        +Ort ort
    }
    class Zeitfenster {
    }
    class Buchung {
        +Zeitpunkt zeitpunkt
        +Text anliegen
    }

    Person <|-- Lehrperson
    Person <|-- Student

    Sekretariat "0..1" -- "0..*" Lehrperson : betreut
    Lehrperson "1" -- "0..*" Sprechstunde : bietet an
    Sprechstunde "1" *-- "1..*" Zeitfenster : besteht aus
    Zeitfenster "1" -- "0..1" Buchung : hat
    Student "1" -- "0..*" Buchung : bucht
```
