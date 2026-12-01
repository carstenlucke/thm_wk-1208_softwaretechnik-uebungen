# Klassendiagramm nach meinen Regeln — Terminplaner

Modelliert nach Beschreibung 3 in [`../fall.md`](../fall.md) und nach
„Meine Regeln für Datenmodelle“ in [`vergleich.md`](vergleich.md).

```mermaid
classDiagram

    class Person {
        <<abstract>>
        -kennung : Kennung
        -name : Name
    }

    class Lehrende {
        -titel : Titel
    }

    class Studierende {
        -studiengang : Studiengang
    }

    class Sekretariat {
        -bezeichnung : Bezeichnung
        -raum : Raum
    }

    class Sprechstunde {
        -datum : Datum
        -beginn : Uhrzeit
        -ende : Uhrzeit
        -ort : Ort
    }

    class Zeitfenster {
    }

    class Buchung {
        -zeitpunkt : Zeitpunkt
        -anliegen : Anliegen
    }

    Person <|-- Lehrende
    Person <|-- Studierende

    Lehrende "1" -- "0..*" Sprechstunde : bietet an
    Sprechstunde "1" *-- "1..*" Zeitfenster : besteht aus
    Zeitfenster "1" -- "0..1" Buchung : hat
    Buchung "0..*" --> "1" Studierende : nennt
    Sekretariat "1" -- "1..*" Lehrende : betreut
```

## Angewandte Regeln

- **Keine künstlichen Schlüssel:** `Kennung` und `Name` stammen aus dem
  Hochschulkonto, ein `id` gibt es nicht. Das Konto selbst wird nicht als
  eigene Klasse geführt, weil Beschreibung 3 es nur als Herkunft der beiden
  Attribute nennt.
- **Fachliche Datentypen:** `Kennung`, `Name`, `Titel`, `Studiengang`,
  `Bezeichnung`, `Raum`, `Datum`, `Uhrzeit`, `Ort`, `Zeitpunkt` und
  `Anliegen` statt `String`, `int` oder `date`.
- **Nur Beschriebenes:** keine Operationen und keine Attribute, die
  Beschreibung 3 nicht nennt — `Zeitfenster` bleibt deshalb leer.
- **Vererbung:** nur die in der Beschreibung angelegte Gemeinsamkeit
  „Jede Person … hat ein Hochschulkonto“; `Lehrende` und `Studierende`
  ergänzen Titel bzw. Studiengang.
- **Komposition:** `Sprechstunde ◆— Zeitfenster`, weil die Zeitfenster mit
  der Sprechstunde gelöscht werden.
- **Multiplizitäten:**
  - genau eine Lehrperson je Sprechstunde, eine Lehrperson bietet
    beliebig viele (auch keine) Sprechstunden an (`1` — `0..*`),
  - mindestens ein Zeitfenster je Sprechstunde (`1..*`),
  - höchstens eine Buchung je Zeitfenster (`0..1`),
  - genau eine Studierende bzw. ein Studierender je Buchung, eine Person
    kann keine oder mehrere Buchungen haben (`0..*` — `1`),
  - höchstens ein Sekretariat je Lehrperson (`0..1`), ein Sekretariat
    betreut mehrere, also mindestens eine Lehrperson (`1..*`).
