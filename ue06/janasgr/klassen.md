# Klassendiagramm des Terminplaners

Grundlage ist Beschreibung 3 („Die Daten des Terminplaners“) in
[`../fall.md`](../fall.md). Modelliert sind nur die dort genannten Klassen,
Merkmale und Beziehungen; Abläufe und Zustände (Beschreibungen 1, 2 und 4)
gehören nicht hierher.

```mermaid
classDiagram
    class Person {
        <<abstract>>
    }

    class Hochschulkonto {
        +String kennung
        +String name
    }

    class Lehrende {
        +String titel
    }

    class Studierende {
        +String studiengang
    }

    class Sprechstunde {
        +Date datum
        +Time beginn
        +Time ende
        +String ort
    }

    class Zeitfenster

    class Buchung {
        +DateTime zeitpunkt
        +String anliegen
    }

    class Sekretariat {
        +String bezeichnung
        +String raum
    }

    Person <|-- Lehrende
    Person <|-- Studierende

    Person "1" *-- "1" Hochschulkonto : hat

    Lehrende "1" -- "0..*" Sprechstunde : bietet an
    Sprechstunde "1" *-- "1..*" Zeitfenster : besteht aus
    Zeitfenster "0..1" -- "1" Buchung : wird gebucht durch
    Studierende "0..*" -- "1" Buchung : bucht
    Sekretariat "0..1" -- "1..*" Lehrende : betreut
```

## Erläuterungen

- **Person** ist abstrakt: Es gibt nur Lehrende und Studierende. Das
  Hochschulkonto mit Kennung und Namen gehört zu jeder Person genau einmal
  (Komposition); alternativ ließen sich `kennung` und `name` direkt als
  Merkmale von `Person` führen.
- **Lehrende** hat zusätzlich einen Titel, **Studierende** einen Studiengang.
  Das Sekretariat ist keine Person und erbt deshalb nicht von `Person`.
- **Sprechstunde → Zeitfenster** ist eine Komposition (gefüllte Raute):
  Ein Zeitfenster gehört zu genau einer Sprechstunde und wird mit ihr
  gelöscht. Eine Sprechstunde besteht aus mindestens einem Zeitfenster.
- **Buchung** ist ein eigenes Objekt, weil sie einen Zeitpunkt und ein
  Anliegen hat; die buchende Person wird über die Assoziation zu
  `Studierende` festgehalten, nicht als Merkmal. Zu jedem Zeitfenster gibt
  es höchstens eine Buchung (`0..1`).
- **Sekretariat** betreut mehrere Lehrende (`1..*`), eine Lehrperson wird
  von höchstens einem Sekretariat betreut (`0..1`).
- **Zeitfenster** hat in Beschreibung 3 keine eigenen Merkmale und bleibt
  deshalb leer.
