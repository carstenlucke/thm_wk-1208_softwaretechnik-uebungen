# Klassendiagramm des Terminplaners

```mermaid
classDiagram
    class Person
    class Hochschulkonto {
        String kennung
        String name
    }
    class Lehrperson {
        String titel
    }
    class StudierendePerson {
        String studiengang
    }
    class Sprechstunde {
        Datum datum
        Uhrzeit beginn
        Uhrzeit ende
        String ort
    }
    class Zeitfenster
    class Buchung {
        DatumUhrzeit buchungszeitpunkt
        String anliegen
    }
    class Sekretariat {
        String bezeichnung
        String raum
    }

    Person <|-- Lehrperson
    Person <|-- StudierendePerson
    Person "1" -- "1" Hochschulkonto : hat
    Lehrperson "1" -- "0..*" Sprechstunde : bietet an
    Sprechstunde "1" *-- "1..*" Zeitfenster : besteht aus
    Zeitfenster "1" -- "0..1" Buchung : hat
    StudierendePerson "1" -- "0..*" Buchung : tätigt
    Sekretariat "0..1" -- "1..*" Lehrperson : betreut
```
