```mermaid
classDiagram
    class Person

    class Hochschulkonto {
        Kennung kennung
        Name name
    }

    class Lehrperson {
        AkademischerTitel titel
    }

    class Studierende {
        Studiengang studiengang
    }

    class Sprechstunde {
        Kalenderdatum datum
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

    note for Hochschulkonto "Fachlicher Schlüssel: kennung"

    Person <|-- Lehrperson
    Person <|-- Studierende
    Person "1" -- "1" Hochschulkonto : hat
    Lehrperson "1" -- "0..*" Sprechstunde : bietet an
    Sprechstunde "1" *-- "1..*" Zeitfenster : besteht aus
    Zeitfenster "1" -- "0..1" Buchung : hat
    Studierende "1" -- "0..*" Buchung : tätigt
    Sekretariat "0..1" -- "2..*" Lehrperson : betreut
```
