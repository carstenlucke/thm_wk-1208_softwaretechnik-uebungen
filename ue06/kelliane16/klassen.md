# Klassendiagramm — Die Daten des Terminplaners

Modell nach Beschreibung 3 in [`../fall.md`](../fall.md).

```mermaid
classDiagram
    class Person {
        <<abstract>>
    }

    class Hochschulkonto {
        +kennung: Text
        +name: Text
    }

    class Lehrende {
        +titel: Text
    }

    class Studierende {
        +studiengang: Text
    }

    class Sprechstunde {
        +datum: Datum
        +beginn: Uhrzeit
        +ende: Uhrzeit
        +ort: Text
    }

    class Zeitfenster

    class Buchung {
        +zeitpunkt: Zeitpunkt
        +anliegen: Text
    }

    class Sekretariat {
        +bezeichnung: Text
        +raum: Text
    }

    Person "1" -- "1" Hochschulkonto : hat
    Lehrende --|> Person
    Studierende --|> Person

    Lehrende "1" -- "0..*" Sprechstunde : bietet an
    Sprechstunde "1" *-- "1..*" Zeitfenster : besteht aus
    Zeitfenster "1" -- "0..1" Buchung : hat
    Buchung "0..*" -- "1" Studierende : gebucht von
    Sekretariat "0..1" -- "1..*" Lehrende : betreut
```
