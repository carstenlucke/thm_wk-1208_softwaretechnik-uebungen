# Klassendiagramm des Terminplaners (mit Regeln)

Erstellt aus Beschreibung 3 in `ue06/fall.md`, strikt nach den Regeln im
Abschnitt „Meine Regeln für Datenmodelle“ in `vergleich.md`.

```mermaid
classDiagram
    class Person {
        Kennung : Kennung
        Name : Name
    }
    class Lehrende {
        Titel : Titel
    }
    class Studierende {
        Studiengang : Studiengang
    }
    class Sekretariat {
        Bezeichnung : Bezeichnung
        Raum : Raum
    }
    class Sprechstunde {
        Datum : Datum
        Beginn : Uhrzeit
        Ende : Uhrzeit
        Ort : Ort
    }
    class Zeitfenster {
    }
    class Buchung {
        Zeitpunkt : Zeitpunkt
        Anliegen : Anliegen
    }

    Person <|-- Lehrende
    Person <|-- Studierende
    Lehrende "1" -- "0..*" Sprechstunde : bietet an
    Sprechstunde "1" *-- "1..*" Zeitfenster : besteht aus
    Zeitfenster "1" -- "0..1" Buchung
    Buchung "0..*" -- "1" Studierende : nennt
    Sekretariat "0..1" -- "1..*" Lehrende : betreut
```
