# Klassendiagramm — Terminplaner

Datenmodell nach Beschreibung 3 in `ue06/fall.md`.

```mermaid
classDiagram
    class Person {
        <<abstract>>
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
        +Zeitpunkt zeitpunkt
        +Anliegen anliegen
    }

    class Sekretariat {
        +Bezeichnung bezeichnung
        +Raum raum
    }

    Person <|-- Lehrperson
    Person <|-- Studierende

    Lehrperson "1" -- "0..*" Sprechstunde : bietet an
    Sprechstunde "1" *-- "1..*" Zeitfenster : besteht aus
    Zeitfenster "1" -- "0..1" Buchung : hat
    Buchung "0..*" -- "1" Studierende : nennt
    Sekretariat "0..1" -- "1..*" Lehrperson : betreut
```
