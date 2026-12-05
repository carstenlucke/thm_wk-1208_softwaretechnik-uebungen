# Klassendiagramm nach meinen Regeln — Terminplaner für die THM

Modelliert nach Beschreibung 3 aus [`../fall.md`](../fall.md) und den Regeln
aus [`vergleich.md`](vergleich.md#meine-regeln-für-datenmodelle).

```mermaid
classDiagram
    class Person
    class Hochschulkonto {
        +kennung : Kennung
        +name : Name
    }
    class Lehrende {
        +titel : Titel
    }
    class Studierende {
        +studiengang : Studiengang
    }
    class Sekretariat {
        +bezeichnung : Bezeichnung
        +raum : Raum
    }
    class Sprechstunde {
        +datum : Datum
        +beginn : Uhrzeit
        +ende : Uhrzeit
        +ort : Ort
    }
    class Zeitfenster
    class Buchung {
        +zeitpunkt : Zeitpunkt
        +anliegen : Text
    }

    Person <|-- Lehrende
    Person <|-- Studierende

    Person "1" -- "1" Hochschulkonto : hat
    Lehrende "1" -- "0..*" Sprechstunde : bietet an
    Sprechstunde "1" *-- "1..*" Zeitfenster : besteht aus
    Zeitfenster "1" -- "0..1" Buchung : hat
    Studierende "1" -- "0..*" Buchung : bucht
    Sekretariat "0..1" -- "1..*" Lehrende : betreut
```

## Umsetzung der Regeln

- **Fachliche Datentypen:** `Kennung`, `Name`, `Titel`, `Studiengang`,
  `Bezeichnung`, `Raum`, `Datum`, `Uhrzeit`, `Zeitpunkt`, `Text` und `Ort`
  ersetzen `String`, `Date`, `Time` und `DateTime`.
- **Keine künstlichen Schlüssel oder Operationen:** Es gibt weder `id` noch
  Methoden.
- **Nur Inhalte aus Beschreibung 3:** Klassen, Attribute und Beziehungen sind
  ausschließlich dort genannt; das `<<abstract>>`-Kennzeichen der
  Ausgangsversion entfällt, weil es nicht im Text steht.
- **Multiplizitäten und Komposition:** Jede Assoziation trägt an beiden Enden
  eine Multiplizität. `Zeitfenster` ist eine Komposition zu `Sprechstunde`,
  weil es laut Text „mit ihr gelöscht“ wird.
