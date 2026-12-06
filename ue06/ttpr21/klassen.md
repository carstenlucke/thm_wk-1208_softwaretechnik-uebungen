# Klassendiagramm des Terminplaners

```mermaid
classDiagram
    class Person {
        + Kennung kennung
        + Name name
    }
    class Lehrende {
        + Titel titel
    }
    class Studierende {
        + Studiengang studiengang
    }
    class Sekretariat {
        + Bezeichnung bezeichnung
        + Raum raum
    }
    class Sprechstunde {
        + Datum datum
        + Uhrzeit beginn
        + Uhrzeit ende
        + Ort ort
    }
    class Zeitfenster {
    }
    class Buchung {
        + Zeitpunkt zeitpunkt
        + Anliegen anliegen
    }

    Person <|-- Lehrende
    Person <|-- Studierende
    Lehrende "1" -- "0..*" Sprechstunde : bietet an
    Sprechstunde "1" *-- "1..*" Zeitfenster
    Zeitfenster "0..1" -- "1" Buchung : gebucht
    Buchung "0..*" -- "1" Studierende : von
    Sekretariat "1..*" -- "0..1" Lehrende : betreut
```
