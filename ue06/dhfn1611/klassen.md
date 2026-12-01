# Klassendiagramm – Terminplaner

```mermaid
classDiagram
    direction TB

    class Person {
        Hochschulkonto konto
    }

    class Hochschulkonto {
        String kennung
        String name
    }

    class Lehrende {
        String titel
    }

    class Studierende {
        String studiengang
    }

    class Sprechstunde {
        Date datum
        Time beginn
        Time ende
        String ort
    }

    class Zeitfenster

    class Buchung {
        DateTime zeitpunkt
        String anliegen
    }

    class Sekretariat {
        String bezeichnung
        String raum
    }

    Person "1" -- "1" Hochschulkonto
    Person <|-- Lehrende
    Person <|-- Studierende

    Lehrende "1" -- "0..*" Sprechstunde
    Sprechstunde "1" *-- "1..*" Zeitfenster

    Studierende "1" -- "0..*" Buchung
    Zeitfenster "1" -- "0..1" Buchung

    Sekretariat "0..1" -- "0..*" Lehrende
```
