```mermaid
classDiagram
    direction TB

    class Person
    class Hochschulkonto {
        kennung
        name
    }
    class Lehrperson {
        titel
    }
    class Studierende {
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
        zeitpunkt
        anliegen
    }
    class Sekretariat {
        bezeichnung
        raum
    }

    Person <|-- Lehrperson
    Person <|-- Studierende
    Person "1" -- "1" Hochschulkonto : hat
    Lehrperson "1" -- "0..*" Sprechstunde : bietet an
    Sprechstunde "1" *-- "1..*" Zeitfenster : besteht aus
    Studierende "1" -- "0..*" Buchung : tätigt
    Zeitfenster "1" -- "0..1" Buchung : hat
    Sekretariat "0..1" -- "1..*" Lehrperson : betreut
```
