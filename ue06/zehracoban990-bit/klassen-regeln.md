# Klassendiagramm — Daten des Terminplaners mit Modellierungsregeln

```mermaid
classDiagram
    class Person {
        <<abstract>>
    }
    class Hochschulkonto {
        +Kennung kennung
        +Name name
    }
    class Lehrperson {
        +Titel titel
    }
    class Studierende {
        +Studiengang studiengang
    }
    class Sprechstunde {
        +Datum datum
        +Uhrzeit beginn
        +Uhrzeit ende
        +Ort ort
    }
    class Zeitfenster
    class Buchung {
        +Zeitpunkt buchungszeitpunkt
        +Anliegen anliegen
    }
    class Sekretariat {
        +Bezeichnung bezeichnung
        +Raum raum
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
