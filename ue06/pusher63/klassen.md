# Klassendiagramm – erste Fassung (ohne zusätzliche Regeln)

Modellierung der Beschreibung 3 aus `ue06/fall.md`. Die erste Fassung verwendet noch allgemeine technische Datentypen; diese werden im zweiten Durchgang überprüft.

```mermaid
classDiagram
    class Person {
        +kennung: string
        +name: string
    }
    class Lehrperson {
        +titel: string
    }
    class Studierende {
        +studiengang: string
    }
    class Sprechstunde {
        +datum: Date
        +beginn: Time
        +ende: Time
        +ort: string
    }
    class Zeitfenster
    class Buchung {
        +zeitpunkt: DateTime
        +anliegen: string
    }
    class Sekretariat {
        +bezeichnung: string
        +raum: string
    }

    Person <|-- Lehrperson
    Person <|-- Studierende
    Lehrperson "1" -- "0..*" Sprechstunde : bietet an
    Sprechstunde "1" *-- "1..*" Zeitfenster : besteht aus
    Zeitfenster "1" -- "0..1" Buchung : hat
    Studierende "1" -- "0..*" Buchung : tätigt
    Sekretariat "0..1" -- "1..*" Lehrperson : betreut
```
