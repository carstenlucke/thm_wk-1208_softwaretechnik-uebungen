# Klassendiagramm (Datenmodell) — Terminplaner

Modelliert nach Beschreibung 3 in [`../fall.md`](../fall.md) unter Beachtung der
Regeln aus [`vergleich.md`](vergleich.md) („Meine Regeln für Datenmodelle“).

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
        ort : Ort
    }

    class Zeitfenster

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
    Sekretariat "0..1" -- "1..*" Lehrende : betreut
```

## Hinweise zur Modellierung

- **Person** fasst die gemeinsamen Angaben des Hochschulkontos zusammen
  (`kennung`, `name`); **Lehrende** und **Studierende** erben davon und ergänzen
  nur die in der Beschreibung genannten Attribute (`titel` bzw. `studiengang`).
- **Sprechstunde** und **Zeitfenster** sind als Komposition modelliert: Ein
  Zeitfenster gehört zu genau einer Sprechstunde und wird mit ihr gelöscht. Die
  gefüllte Raute steht an der Sprechstunde.
- Die Multiplizitäten folgen direkt aus dem Text: „beliebig viele“ → `0..*`,
  „genau einer/eine“ → `1`, „mindestens einem“ → `1..*`, „höchstens eine“ →
  `0..1`, „mehrere“ → `1..*`.
- **Zeitfenster** hat keine eigenen in der Beschreibung genannten Attribute.
- Das Diagramm enthält nur Klassen, Attribute, Beziehungen und Multiplizitäten,
  keine Operationen und keine technischen Datentypen.
