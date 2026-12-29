# Klassendiagramm mit Regeln — Terminplaner für die THM

Entstanden mit den Regeln aus `vergleich.md` („Meine Regeln für Datenmodelle“).

```mermaid
classDiagram
    direction LR

    class Hochschulkonto {
        kennung : Kennung
        name : Name
    }

    class Lehrperson {
        titel : Text
    }

    class Studierende {
        studiengang : Text
    }

    class Sekretariat {
        bezeichnung : Text
        raum : Raum
    }

    class Sprechstunde {
        datum : Datum
        beginn : Uhrzeit
        ende : Uhrzeit
        ort : Raum
    }

    class Zeitfenster

    class Buchung {
        zeitpunkt : Zeitpunkt
        anliegen : Text
    }

    Hochschulkonto <|-- Lehrperson
    Hochschulkonto <|-- Studierende

    Sekretariat "0..1" -- "1..*" Lehrperson : betreut
    Lehrperson "1" -- "0..*" Sprechstunde : bietet an
    Sprechstunde "1" *-- "1..*" Zeitfenster : besteht aus
    Zeitfenster "1" -- "0..1" Buchung : gebucht durch
    Buchung "0..*" -- "1" Studierende : nennt
```
