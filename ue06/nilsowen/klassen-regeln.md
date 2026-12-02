# Klassendiagramm — Terminplaner (mit meinen Regeln)

Datenmodell nach Beschreibung 3 in `ue06/fall.md`, erstellt nach den Regeln
aus `vergleich.md`: fachliche Datentypen, keine künstlichen Schlüssel, keine
Operationen, keine Sichtbarkeiten, keine `<<abstract>>`-Markierung und an
beiden Enden jeder Assoziation eine Multiplizität. Zeitfenster werden mit
ihrer Sprechstunde gelöscht, deshalb eine Komposition.

```mermaid
classDiagram
    class Person {
        Kennung kennung
        Name name
    }

    class Lehrperson {
        Titel titel
    }

    class Studierende {
        Studiengang studiengang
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

    class Sekretariat {
        Bezeichnung bezeichnung
        Raum raum
    }

    Person <|-- Lehrperson
    Person <|-- Studierende

    Lehrperson "1" -- "0..*" Sprechstunde : bietet an
    Sprechstunde "1" *-- "1..*" Zeitfenster : besteht aus
    Zeitfenster "1" -- "0..1" Buchung : hat
    Studierende "1" -- "0..*" Buchung : bucht
    Sekretariat "0..1" -- "1..*" Lehrperson : betreut
```
