# Klassendiagramm — Die Daten des Terminplaners

Datenmodell nach Beschreibung 3 in [`ue06/fall.md`](../fall.md).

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

    class Sekretariat {
        bezeichnung : Bezeichnung
        raum : Raum
    }

    Person <|-- Lehrende
    Person <|-- Studierende

    Lehrende "1" -- "0..*" Sprechstunde : bietet an
    Sprechstunde "1" *-- "1..*" Zeitfenster : besteht aus
    Zeitfenster "1" -- "0..1" Buchung : hat
    Studierende "1" -- "0..*" Buchung : bucht
    Sekretariat "1" -- "0..*" Lehrende : betreut
```
