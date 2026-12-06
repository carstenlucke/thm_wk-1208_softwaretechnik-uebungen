# Klassendiagramm — Terminplaner

```mermaid
classDiagram
    class Person {
        Kennung : Text
        Name : Text
    }

    class Lehrende {
        Titel : Text
    }

    class Studierende {
        Studiengang : Text
    }

    class Sprechstunde {
        Datum : Datum
        Beginn : Uhrzeit
        Ende : Uhrzeit
        Ort : Text
    }

    class Zeitfenster {
    }

    class Buchung {
        Zeitpunkt : Zeitpunkt
        Anliegen : Text
    }

    class Sekretariat {
        Bezeichnung : Text
        Raum : Text
    }

    Person <|-- Lehrende
    Person <|-- Studierende

    Lehrende "1" -- "*" Sprechstunde : bietet an
    Sprechstunde "1" *-- "1..*" Zeitfenster : besteht aus
    Zeitfenster "1" -- "0..1" Buchung : hat
    Studierende "1" -- "*" Buchung : bucht
    Sekretariat "0..1" -- "*" Lehrende : betreut
```
