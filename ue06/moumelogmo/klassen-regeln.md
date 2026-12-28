# Klassendiagramm des Terminplaners — mit meinen Regeln

Datenmodell nach Beschreibung 3 in [`../fall.md`](../fall.md), erstellt nach
den Regeln aus [`vergleich.md`](vergleich.md#meine-regeln-für-datenmodelle).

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
    Sprechstunde "1" *-- "1..*" Zeitfenster : besteht aus
    Zeitfenster "1" -- "0..1" Buchung : hat
    Studierende "1" -- "0..*" Buchung : bucht
    Sekretariat "1" -- "1..*" Lehrperson : betreut
```

## Wie die Regeln umgesetzt sind

- **Schlüssel:** `Kennung` ist der einzige Schlüssel; er ist in Beschreibung 3
  genannt. Künstliche Schlüssel wie `id` gibt es nicht.
- **Datentypen:** Statt technischer Typen stehen fachliche Typen wie
  `Kennung`, `Name`, `Datum`, `Uhrzeit`, `Ort` und `Raum`.
- **Nur Genanntes:** Es gibt keine erfundenen Klassen, Attribute oder
  Operationen. `Zeitfenster` bleibt deshalb ohne Attribute, weil Beschreibung 3
  keine nennt.
- **Multiplizitäten:** Jede Assoziation und Komposition trägt an beiden Enden
  eine Angabe, etwa `1` zu `0..*` bei „bietet an“ und `1` zu `0..1` bei
  „hat“ (höchstens eine Buchung je Zeitfenster).
- **Komposition:** `Zeitfenster` wird mit seiner `Sprechstunde` gelöscht,
  darum die gefüllte Raute an `Sprechstunde`.
- **Generalisierung:** `Lehrperson` und `Studierende` erben `Kennung` und
  `Name` von `Person`; nur die jeweils eigenen Attribute stehen in den
  Unterklassen.

## Hinweise zum Modell

- **Hochschulkonto:** Kennung und Name stehen direkt an `Person`, weil
  Beschreibung 3 das Konto nur über diese beiden Angaben beschreibt.
- **Buchung:** Für die Beziehung `Zeitfenster`–`Buchung` ist eine Assoziation
  gewählt, weil die Beschreibung nicht sagt, dass eine Buchung mit dem
  Zeitfenster gelöscht wird.
- **Sekretariat:** Ein Sekretariat betreut mehrere Lehrende (`1..*`), jede
  Lehrperson wird von höchstens einem Sekretariat betreut (`0..1`).
