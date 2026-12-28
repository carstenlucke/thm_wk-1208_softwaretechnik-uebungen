# Klassendiagramm — Daten des Terminplaners

```mermaid
classDiagram
    class Person {
        kennung : Kennung
        name : Name
    }

    class Lehrende {
        titel : Titel
    }

    class Studierende {
        studiengang : Studiengang
    }

    class Sekretariat {
        bezeichnung : Bezeichnung
        raum : Raum
    }

    class Sprechstunde {
        datum : Datum
        beginn : Uhrzeit
        ende : Uhrzeit
        ort : Ort
    }

    class Zeitfenster

    class Buchung {
        zeitpunkt : Zeitpunkt
        anliegen : Anliegen
    }

    Person <|-- Lehrende
    Person <|-- Studierende

    Lehrende "1" -- "0..*" Sprechstunde : bietet an
    Sprechstunde "1" *-- "1..*" Zeitfenster : besteht aus
    Zeitfenster "1" -- "0..1" Buchung
    Studierende "1" -- "0..*" Buchung : bucht
    Sekretariat "0..1" -- "1..*" Lehrende : betreut
```
