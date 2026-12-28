# Klassendiagramm nach meinen Regeln — Die Daten des Terminplaners

Datenmodell nach Beschreibung 3 in [`ue06/fall.md`](../fall.md), umgesetzt nach
„Meine Regeln für Datenmodelle“ in [`vergleich.md`](vergleich.md):

- nur zentrale Begriffe der Anwendung als Entitätstypen,
- Attribute mit fachlichen Datentypen,
- Kardinalitäten an jeder Beziehung,
- Komposition, wo das Ganze mit seinen Teilen gelöscht wird.

```mermaid
classDiagram
    class Person {
        <<abstract>>
        kennung : Kennung
        name : Name
    }

    class Lehrende {
        titel : Titel
    }

    class Studierende {
        studiengang : Studiengang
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

    class Sekretariat {
        bezeichnung : Bezeichnung
        raum : Raum
    }

    Person <|-- Lehrende
    Person <|-- Studierende

    Lehrende "1" -- "0..*" Sprechstunde : bietet an
    Sprechstunde "1" *-- "1..*" Zeitfenster : besteht aus
    Zeitfenster "1" -- "0..1" Buchung : hat
    Studierende "1" -- "0..*" Buchung : bucht
    Sekretariat "1" -- "0..*" Lehrende : betreut
```
