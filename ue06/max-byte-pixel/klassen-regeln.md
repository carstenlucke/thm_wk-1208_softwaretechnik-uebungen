# Klassendiagramm — Terminplaner der THM

```mermaid
classDiagram
    class Person {
        <<abstract>>
        +kennung: Kennung
        +name: Name
    }

    class Lehrperson {
        +titel: Titel
    }

    class Studierende {
        +studiengang: Studiengang
    }

    class Sprechstunde {
        +datum: Datum
        +beginn: Uhrzeit
        +ende: Uhrzeit
        +ort: Ort
    }

    class Zeitfenster

    class Buchung {
        +zeitpunkt: Zeitpunkt
        +anliegen: Anliegen
    }

    class Sekretariat {
        +bezeichnung: Bezeichnung
        +raum: Raum
    }

    Person <|-- Lehrperson
    Person <|-- Studierende

    Lehrperson "1" --> "0..*" Sprechstunde : bietet an
    Sprechstunde "1" *-- "1..*" Zeitfenster : besteht aus
    Zeitfenster "1" o-- "0..1" Buchung : hat
    Studierende "1" --> "0..*" Buchung : bucht
    Sekretariat "0..1" --> "1..*" Lehrperson : betreut
```
