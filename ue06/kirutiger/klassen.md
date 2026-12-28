# Klassendiagramm — Die Daten des Terminplaners

Modelliert nach Beschreibung 3 in [`../fall.md`](../fall.md).

```mermaid
classDiagram
    class Person {
        <<abstract>>
    }

    class Hochschulkonto {
        +kennung: Kennung
        +name: Name
    }

    class Lehrende {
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

    Person <|-- Lehrende
    Person <|-- Studierende
    Person "1" -- "1" Hochschulkonto

    Sekretariat "0..1" -- "0..*" Lehrende
    Lehrende "1" -- "0..*" Sprechstunde
    Sprechstunde "1" *-- "1..*" Zeitfenster
    Zeitfenster "1" -- "0..1" Buchung
    Studierende "1" -- "0..*" Buchung
```
