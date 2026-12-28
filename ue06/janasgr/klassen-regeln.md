# Klassendiagramm des Terminplaners — mit meinen Regeln

Grundlage ist Beschreibung 3 („Die Daten des Terminplaners“) in
[`../fall.md`](../fall.md). Das Diagramm folgt den Regeln aus
[`vergleich.md`](vergleich.md#meine-regeln-für-datenmodelle):

- **Aufbau:** Es kommen nur Klassen, Merkmale und Beziehungen vor, die im
  Text genannt sind. Nichts ist ergänzt.
- **Darstellung:** Keine technischen Typen (kein `String`, `int`, `Date`).
  Stattdessen stehen alltägliche deutsche Begriffe als Typen
  (`Datum`, `Uhrzeit`, `Zeitpunkt` …).

```mermaid
classDiagram
    class Person {
        <<abstract>>
        +kennung: Kennung
        +name: Name
    }

    class Lehrende {
        +titel: Titel
    }

    class Studierende {
        +studiengang: Studiengang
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

    class Sekretariat {
        +bezeichnung: Bezeichnung
        +raum: Raum
    }

    Person <|-- Lehrende
    Person <|-- Studierende

    Lehrende "1" -- "0..*" Sprechstunde : bietet an
    Sprechstunde "1" *-- "1..*" Zeitfenster : besteht aus
    Zeitfenster "1" -- "0..1" Buchung : hat
    Studierende "1" -- "0..*" Buchung : bucht
    Sekretariat "0..1" -- "1..*" Lehrende : betreut
```

## Wie die Regeln hier wirken

- **Person** trägt Kennung und Namen, weil „jede Person … ein Hochschulkonto
  mit Kennung und Namen“ hat. Lehrende und Studierende erben davon, weil sie
  laut Text „zusätzlich“ Titel bzw. Studiengang führen. Ein eigenes
  Hochschulkonto-Objekt wäre eine zusätzliche Klasse, die der Text nicht
  verlangt.
- **Das Sekretariat erbt nicht von Person**, weil es keine Person ist: Es hat
  eine Bezeichnung und einen Raum.
- **Sprechstunde → Zeitfenster** ist eine Komposition (gefüllte Raute), weil
  ein Zeitfenster „zu genau einer Sprechstunde“ gehört und „mit ihr
  gelöscht“ wird. Eine Sprechstunde besteht aus „mindestens einem“
  Zeitfenster (`1..*`).
- **Zeitfenster → Buchung** ist eine einfache Assoziation mit `0..1`, weil es
  „für jedes Zeitfenster … höchstens eine Buchung“ gibt. Buchung wird nicht
  Teil der Sprechstunde, sondern bleibt ein eigenes Objekt mit Zeitpunkt und
  Anliegen.
- **Buchung → Studierende** ist `1`, weil eine Buchung genau die Studentin
  oder den Studenten nennt, die oder der gebucht hat. Die Gegenseite ist
  `0..*`, weil eine Person mehrere Buchungen haben kann.
- **Lehrende → Sprechstunde** ist `0..*`, weil eine Lehrperson „beliebig
  viele“ Sprechstunden anbietet.
- **Sekretariat → Lehrende** ist `1..*` (ein Sekretariat betreut „mehrere“
  Lehrende), die Gegenseite `0..1` („höchstens ein“ Sekretariat je
  Lehrperson).
- **Zeitfenster** bleibt ohne Merkmale, weil der Text ihm keine gibt.
- **Typen** sind durchgehend deutsche Alltagsbegriffe statt `String` oder
  `Date`. `Datum`, `Uhrzeit` und `Zeitpunkt` beschreiben, was der Text nennt,
  ohne eine technische Umsetzung vorwegzunehmen.
