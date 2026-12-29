# Klassendiagramm — Terminplaner für die THM

```mermaid
classDiagram
    direction LR

    class Hochschulkonto {
        kennung : String
        name : String
    }

    class Person {
        <<abstract>>
    }

    class Lehrperson {
        titel : String
    }

    class Studierende {
        studiengang : String
    }

    class Sekretariat {
        bezeichnung : String
        raum : String
    }

    class Sprechstunde {
        datum : Date
        beginn : Time
        ende : Time
        ort : String
    }

    class Zeitfenster {
        beginn : Time
        ende : Time
    }

    class Buchung {
        zeitpunkt : DateTime
        anliegen : String
    }

    Person <|-- Lehrperson
    Person <|-- Studierende
    Person "1" -- "1" Hochschulkonto : hat

    Sekretariat "0..1" -- "1..*" Lehrperson : betreut
    Lehrperson "1" -- "0..*" Sprechstunde : bietet an
    Sprechstunde "1" *-- "1..*" Zeitfenster : besteht aus
    Zeitfenster "1" -- "0..1" Buchung : ist gebucht durch
    Buchung "0..*" --> "1" Studierende : gebucht von
```
