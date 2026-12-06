# Klassendiagramm — ohne Modellierungsregeln

```mermaid
classDiagram
    class Person {
        Kennung Kennung
        Name Name
    }
    class Lehrperson {
        Titel Titel
    }
    class Studierende {
        Studiengang Studiengang
    }
    class Sprechstunde {
        Datum Datum
        Beginn Uhrzeit
        Ende Uhrzeit
        Ort Ort
    }
    class Zeitfenster
    class Buchung {
        Zeitpunkt Zeitpunkt
        Anliegen Anliegen
    }
    class Sekretariat {
        Bezeichnung Bezeichnung
        Raum Raum
    }

    Person <|-- Lehrperson
    Person <|-- Studierende
    Lehrperson "1" -- "0..*" Sprechstunde : bietet
    Sprechstunde "1" *-- "1..*" Zeitfenster : besteht aus
    Zeitfenster "1" -- "0..1" Buchung : hat
    Studierende "1" -- "0..*" Buchung : bucht
    Sekretariat "0..1" -- "1..*" Lehrperson : betreut
