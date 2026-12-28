# Klassendiagramm — Daten des Terminplaners

Datenmodell nach Beschreibung 3.

```mermaid
classDiagram
    class Person {
        kennung : Kennung
        name : Name
    }

    class Lehrperson {
        titel : Titel
    }

    class Student {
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
    Person <|-- Student

    Lehrperson "1" -- "0..*" Sprechstunde : bietet an
    Sprechstunde "1" *-- "1..*" Zeitfenster : besteht aus
    Zeitfenster "1" -- "0..1" Buchung : hat
    Student "1" -- "0..*" Buchung : bucht
    Sekretariat "0..1" -- "1..*" Lehrperson : betreut
```

Die gefüllte Raute zwischen `Sprechstunde` und `Zeitfenster` kennzeichnet eine Komposition: Eine Sprechstunde besteht aus mindestens einem Zeitfenster, jedes Zeitfenster gehört zu genau einer Sprechstunde und wird mit ihr gelöscht.
