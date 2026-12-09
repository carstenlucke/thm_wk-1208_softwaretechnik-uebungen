# Klassendiagramm — Die Daten des Terminplaners

```mermaid
classDiagram

    class Person {
        +String kennung
        +String name
    }

    class Lehrende {
        +String titel
    }

    class Studierende {
        +String studiengang
    }

    class Sprechstunde {
        +String datum
        +DateTime beginn
        +DateTime ende
        +String ort
    }

    class Zeitfenster {
        +DateTime beginn
        +DateTime ende
    }

    class Buchung {
        +String anliegen
        +DateTime zeitpunkt
    }

    class Sekretariat {
        +String bezeichnung
        +String raum
    }

    Person <|-- Lehrende
    Person <|-- Studierende

    Lehrende "1" --> "0..*" Sprechstunde : bietet an

    Sprechstunde "1" *-- "1..*" Zeitfenster : besteht aus

    Zeitfenster "1" --> "0..1" Buchung : hat

    Buchung "1" --> "1" Studierende : bucht

    Sekretariat "1" --> "0..*" Lehrende : betreut
```

Entnommen aus **Beschreibung 3 — „Die Daten des Terminplaners"** in
`ue06/fall.md`.
