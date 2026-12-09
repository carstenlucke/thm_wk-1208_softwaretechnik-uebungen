# Klassendiagramm — Die Daten des Terminplaners

```mermaid
classDiagram

    class Person {
        +Kennung kennung
        +Name name
    }

    class Lehrende {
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

    class Zeitfenster {
        +Uhrzeit beginn
        +Uhrzeit ende
    }

    class Buchung {
        +Anliegen anliegen
        +Uhrzeit zeitpunkt
    }

    class Sekretariat {
        +Bezeichnung bezeichnung
        +Raum raum
    }

    Person <|-- Lehrende
    Person <|-- Studierende

    Lehrende "1" --> "0..*" Sprechstunde : bietet an

    Sprechstunde "1" *-- "1..*" Zeitfenster : besteht aus

    Zeitfenster "1" --> "0..1" Buchung : hat

    Studierende "1" --> "0..*" Buchung : bucht

    Sekretariat "1" --> "0..*" Lehrende : betreut
```

Entnommen aus **Beschreibung 3 — „Die Daten des Terminplaners"** in
`ue06/fall.md`.
