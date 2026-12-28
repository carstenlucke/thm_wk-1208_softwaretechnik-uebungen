# Klassendiagramm — Datenmodell des Terminplaners

Modelliert nach Beschreibung 3 in [`../fall.md`](../fall.md). Das Diagramm
zeigt nur die Daten, also Klassen mit Attributen und fachlichen Datentypen,
Assoziationen mit Multiplizitäten sowie eine Generalisierung und eine
Komposition; Operationen kommen in einem Datenmodell nicht vor.

```mermaid
classDiagram
    class Person {
        kennung : Kennung
        name : Name
    }

    class Lehrperson {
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

    Person <|-- Lehrperson
    Person <|-- Studierende

    Lehrperson "1" -- "0..*" Sprechstunde : bietet an
    Sprechstunde "1" *-- "1..*" Zeitfenster : besteht aus
    Zeitfenster "1" -- "0..1" Buchung : hat
    Studierende "1" -- "0..*" Buchung : bucht
    Sekretariat "0..1" -- "0..*" Lehrperson : betreut
```

## Hinweise zur Modellierung

- **Person** ist die Oberklasse von **Lehrperson** und **Studierende**; die
  Attribute `kennung` und `name` des Hochschulkontos stehen deshalb einmal in
  `Person`, die besonderen Angaben `titel` bzw. `studiengang` in den
  Unterklassen.
- **Sprechstunde** und **Zeitfenster** stehen in einer Komposition, weil ein
  Zeitfenster zu genau einer Sprechstunde gehört und mit ihr gelöscht wird.
  Die gefüllte Raute steht an der Sprechstunde, die Teile tragen `1..*`,
  denn eine Sprechstunde besteht aus mindestens einem Zeitfenster.
- **Zeitfenster** und **Buchung** sind über eine einfache Assoziation
  verbunden: Zu jedem Zeitfenster gehört höchstens eine Buchung (`0..1`),
  jede Buchung gehört zu genau einem Zeitfenster.
- **Lehrperson** bietet `0..*` Sprechstunden an („beliebig viele“), wird aber
  von höchstens einem **Sekretariat** betreut (`0..1`), während ein
  Sekretariat mehrere Lehrende betreut (`0..*`).
- **Zeitfenster** hat in Beschreibung 3 keine eigenen Attribute; Beginn und
  Ende ergeben sich aus der Sprechstunde und den 15-Minuten-Fenstern.
