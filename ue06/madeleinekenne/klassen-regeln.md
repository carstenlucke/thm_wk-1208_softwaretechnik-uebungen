# Klassendiagramm nach Regeln — Daten des Terminplaners

Modell nach Beschreibung 3 aus `ue06/fall.md`, erstellt nach den Regeln im
Abschnitt „Meine Regeln für Datenmodelle“ in `vergleich.md`. Der dort genannte
„Zeitslot“ ist das „Zeitfenster“ aus der Beschreibung.

```mermaid
classDiagram
    class Person {
        <<abstract>>
    }

    class Hochschulkonto {
        kennung : Kennung
        name : Name
    }

    class Lehrperson {
        titel : Titel
    }

    class Studierende {
        studiengang : Studiengang
    }

    class Sekretariat {
        bezeichnung : Bezeichnung
        raum : Raum
    }

    class Sprechstunde {
        datum : Datum
        beginn : Uhrzeit
        ende : Uhrzeit
        ort : Raum
    }

    class Zeitfenster {
    }

    class Buchung {
        zeitpunkt : Zeitpunkt
        anliegen : Anliegen
    }

    Person "1" --> "1" Hochschulkonto : hat
    Person <|-- Lehrperson
    Person <|-- Studierende
    Lehrperson "1" --> "0..*" Sprechstunde : bietet an
    Sprechstunde "1" *-- "1..*" Zeitfenster : besteht aus
    Zeitfenster "1" --> "0..1" Buchung : hat
    Buchung "0..*" --> "1" Studierende : nennt
    Sekretariat "0..1" --> "1..*" Lehrperson : betreut
```
