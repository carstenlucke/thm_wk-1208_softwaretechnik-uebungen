# Klassendiagramm — mit Modellierungsregeln

## Verwendete Modellierungsregeln

- Verwende nur Klassen, die sich aus der Aufgabenbeschreibung ergeben.
- Ergänze keine künstlichen Schlüssel oder nicht genannten Attribute.
- Verwende fachliche Datentypen statt technischer Standardtypen.
- Verwende keine Operationen im Datenmodell.
- Stelle gemeinsame Eigenschaften durch Vererbung dar, wenn mehrere Klassen diese gemeinsam besitzen.
- Gib bei jeder Assoziation die Multiplizitäten an beiden Enden an.
- Verwende Komposition, wenn ein Teilobjekt mit seinem Ganzen gelöscht wird.

## Ergebnis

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
