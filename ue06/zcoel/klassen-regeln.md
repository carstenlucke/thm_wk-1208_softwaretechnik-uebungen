# Aufgabe 3 — Klassendiagramm nach meinen Regeln (Beschreibung 3)

Angewandt: keine künstlichen Schlüssel, fachliche Datentypen, keine
erfundenen Klassen oder Operationen, Multiplizitäten an beiden Enden nach
dem Text, Komposition für die Zeitfenster.

```mermaid
classDiagram
    class Person {
        +kennung : Kennung
        +name : Name
    }

    class Lehrperson {
        +titel : Titel
    }

    class Studierende {
        +studiengang : Studiengang
    }

    class Sekretariat {
        +bezeichnung : Bezeichnung
        +raum : Raum
    }

    class Sprechstunde {
        +datum : Datum
        +beginn : Uhrzeit
        +ende : Uhrzeit
        +ort : Ort
    }

    class Zeitfenster {
    }

    class Buchung {
        +zeitpunkt : Zeitpunkt
        +anliegen : Text
    }

    Person <|-- Lehrperson
    Person <|-- Studierende

    Sekretariat "0..1" -- "1..*" Lehrperson : betreut
    Lehrperson "1" -- "0..*" Sprechstunde : bietet an
    Sprechstunde "1" *-- "1..*" Zeitfenster : besteht aus
    Zeitfenster "1" -- "0..1" Buchung : hat
    Studierende "1" -- "0..*" Buchung : bucht
```
