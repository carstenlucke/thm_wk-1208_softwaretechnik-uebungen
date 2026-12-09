# Klassendiagramm — Terminplaner

Modelliert nach Beschreibung 3 in [`../fall.md`](../fall.md).

```mermaid
classDiagram
    direction TB

    class Person {
        <<abstract>>
        -kennung : String
        -name : String
    }

    class Lehrende {
        -titel : String
    }

    class Studierende {
        -studiengang : String
    }

    class Sekretariat {
        -bezeichnung : String
        -raum : String
    }

    class Sprechstunde {
        -datum : Datum
        -beginn : Uhrzeit
        -ende : Uhrzeit
        -ort : String
    }

    class Zeitfenster {
    }

    class Buchung {
        -zeitpunkt : Zeitpunkt
        -anliegen : String
    }

    Person <|-- Lehrende
    Person <|-- Studierende

    Lehrende "1" --> "0..*" Sprechstunde : bietet an
    Sprechstunde "1" *-- "1..*" Zeitfenster : besteht aus
    Zeitfenster "1" -- "0..1" Buchung : hat
    Buchung "0..*" --> "1" Studierende : gebucht von
    Sekretariat "0..1" -- "0..*" Lehrende : betreut
```

## Erläuterungen

- **Person** bündelt Kennung und Name des Hochschulkontos und ist abstrakt;
  **Lehrende** und **Studierende** erben davon und ergänzen Titel bzw.
  Studiengang. Ein **Sekretariat** ist keine Person, sondern eine
  Organisationseinheit mit Bezeichnung und Raum.
- **Lehrende → Sprechstunde**: eine Lehrperson bietet beliebig viele
  Sprechstunden an (`0..*`), jede Sprechstunde gehört zu genau einer
  Lehrperson (`1`).
- **Sprechstunde ◆— Zeitfenster** ist eine Komposition: die Sprechstunde
  besteht aus mindestens einem Zeitfenster (`1..*`), und die Zeitfenster
  werden mit ihr gelöscht.
- **Zeitfenster — Buchung**: zu jedem Zeitfenster gehört höchstens eine
  Buchung (`0..1`), umgekehrt gehört eine Buchung zu genau einem Zeitfenster.
- **Buchung → Studierende**: jede Buchung nennt genau die buchende Person
  (`1`), eine Studierende kann mehrere Buchungen haben (`0..*`).
- **Sekretariat — Lehrende**: ein Sekretariat betreut mehrere Lehrende
  (`0..*`), jede Lehrperson wird von höchstens einem Sekretariat betreut
  (`0..1`).
- **Zeitfenster** hat in Beschreibung 3 keine eigenen Attribute; Beginn und
  Ende ergeben sich aus der 15-Minuten-Teilung der Sprechstunde.
