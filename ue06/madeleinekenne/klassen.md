# Klassendiagramm — Daten des Terminplaners

Modell nach Beschreibung 3 aus `ue06/fall.md`.

```mermaid
classDiagram
    class Person {
        <<abstract>>
    }

    class Hochschulkonto {
        kennung : Kennung
        name : Name
    }

    class Lehrperson {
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
        ort : Raum
    }

    class Zeitfenster {
    }

    class Buchung {
        zeitpunkt : Zeitpunkt
        anliegen : Anliegen
    }

    Person "1" --> "1" Hochschulkonto : hat
    Person <|-- Lehrperson
    Person <|-- Studierende
    Lehrperson "1" --> "0..*" Sprechstunde : bietet an
    Sprechstunde "1" *-- "1..*" Zeitfenster : besteht aus
    Zeitfenster "1" --> "0..1" Buchung : hat
    Buchung "0..*" --> "1" Studierende : nennt
    Sekretariat "0..1" --> "0..*" Lehrperson : betreut
```
