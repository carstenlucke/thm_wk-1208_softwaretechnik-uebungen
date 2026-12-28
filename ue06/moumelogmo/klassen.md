# Klassendiagramm des Terminplaners

Datenmodell nach Beschreibung 3 in [`../fall.md`](../fall.md).

```mermaid
classDiagram
    class Person {
        <<abstract>>
        Kennung kennung
        Name name
    }

    class Lehrperson {
        Titel titel
    }

    class Studierende {
        Studiengang studiengang
    }

    class Sekretariat {
        Bezeichnung bezeichnung
        Raum raum
    }

    class Sprechstunde {
        Datum datum
        Uhrzeit beginn
        Uhrzeit ende
        Ort ort
    }

    class Zeitfenster

    class Buchung {
        Zeitpunkt zeitpunkt
        Anliegen anliegen
    }

    Person <|-- Lehrperson
    Person <|-- Studierende

    Lehrperson "1" -- "0..*" Sprechstunde : bietet an
    Sprechstunde *-- "1..*" Zeitfenster : besteht aus
    Zeitfenster "1" -- "0..1" Buchung : hat
    Studierende "1" -- "0..*" Buchung : bucht
    Sekretariat "1" -- "1..*" Lehrperson : betreut
```

## Hinweise zum Modell

- **Hochschulkonto:** Kennung und Name stehen direkt an `Person`; ein eigenes
  Konto-Objekt nennt Beschreibung 3 nicht.
- **Zeitfenster:** Beschreibung 3 nennt keine Attribute; aus Beschreibung 1
  (Zeitfenster zu 15 Minuten) ließen sich Beginn und Ende ergänzen.
- **Komposition:** `Zeitfenster` wird mit seiner `Sprechstunde` gelöscht,
  darum die gefüllte Raute an `Sprechstunde`.
