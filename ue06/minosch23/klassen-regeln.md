# Klassendiagramm des Terminplaners

```mermaid
classDiagram
    class Person
    class Hochschulkonto {
        Kennung kennung
        Name name
    }
    class Lehrperson {
        Titel titel
    }
    class StudierendePerson {
        Studiengang studiengang
    }
    class Sprechstunde {
        Datum datum
        Uhrzeit beginn
        Uhrzeit ende
        Ort ort
    }
    class Zeitfenster
    class Buchung {
        Zeitpunkt buchungszeitpunkt
        Anliegen anliegen
    }
    class Sekretariat {
        Bezeichnung bezeichnung
        Raum raum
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
