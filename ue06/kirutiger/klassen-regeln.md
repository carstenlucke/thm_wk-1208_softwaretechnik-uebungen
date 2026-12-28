# Klassendiagramm nach meinen Regeln — Die Daten des Terminplaners

Modelliert nach Beschreibung 3 in [`../fall.md`](../fall.md), diesmal streng
nach [„Meine Regeln für Datenmodelle“](vergleich.md):

- nur Attribute und Klassen, die im Text genannt sind, keine künstlichen IDs,
- fachliche Datentypen statt technischer Typen wie `String` oder `int`,
- genaue Multiplizität an jedem Linienende,
- nur die im Text genannten Klassen und Verbindungen.

```mermaid
classDiagram
    class Person {
        <<abstract>>
    }

    class Hochschulkonto {
        +kennung: Kennung
        +name: Name
    }

    class Lehrende {
        +titel: Titel
    }

    class Studierende {
        +studiengang: Studiengang
    }

    class Sekretariat {
        +bezeichnung: Bezeichnung
        +raum: Raum
    }

    class Sprechstunde {
        +datum: Datum
        +beginn: Uhrzeit
        +ende: Uhrzeit
        +ort: Ort
    }

    class Zeitfenster

    class Buchung {
        +zeitpunkt: Zeitpunkt
        +anliegen: Anliegen
    }

    Person <|-- Lehrende
    Person <|-- Studierende
    Person "1" -- "1" Hochschulkonto

    Sekretariat "0..1" -- "1..*" Lehrende
    Lehrende "1" -- "0..*" Sprechstunde
    Sprechstunde "1" *-- "1..*" Zeitfenster
    Zeitfenster "1" -- "0..1" Buchung
    Studierende "1" -- "0..*" Buchung
```
