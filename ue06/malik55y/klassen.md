# Klassendiagramm — Terminplaner (Beschreibung 3)

```mermaid
classDiagram
    class Person

    class Hochschulkonto {
        +kennung: Kennung
        +name: Name
    }

    class Lehrperson {
        +titel: Titel
    }

    class Studierende {
        +studiengang: Studiengang
    }

    class Sekretariat {
        +bezeichnung: Bezeichnung
        +raum: Raum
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

    Person <|-- Lehrperson
    Person <|-- Studierende
    Person "1" --> "1" Hochschulkonto : hat

    Lehrperson "1" --> "0..*" Sprechstunde : bietet an
    Sprechstunde "1" *-- "1..*" Zeitfenster : besteht aus
    Zeitfenster "1" --> "0..1" Buchung : hat
    Studierende "1" --> "0..*" Buchung : bucht

    Sekretariat "0..1" -- "1..*" Lehrperson : betreut
```
