# Klassendiagramm nach meinen Regeln — Die Daten des Terminplaners

Modell nach Beschreibung 3 in [`../fall.md`](../fall.md), erstellt nach den
Regeln aus [`vergleich.md`](vergleich.md):

- keine Sichtbarkeitsmodifikatoren
- `string` statt `Text` als Typ
- Hochschulkonto ist keine Klasse — Kennung und Name gehören direkt zur Person

```mermaid
classDiagram
    class Person {
        <<abstract>>
        kennung: string
        name: string
    }

    class Lehrende {
        titel: string
    }

    class Studierende {
        studiengang: string
    }

    class Sprechstunde {
        datum: Datum
        beginn: Uhrzeit
        ende: Uhrzeit
        ort: string
    }

    class Zeitfenster

    class Buchung {
        zeitpunkt: Zeitpunkt
        anliegen: string
    }

    class Sekretariat {
        bezeichnung: string
        raum: string
    }

    Person <|-- Lehrende
    Person <|-- Studierende

    Lehrende "1" -- "0..*" Sprechstunde : bietet an
    Sprechstunde "1" *-- "1..*" Zeitfenster : besteht aus
    Zeitfenster "1" -- "0..1" Buchung : hat
    Buchung "0..*" -- "1" Studierende : gebucht von
    Sekretariat "0..1" -- "1..*" Lehrende : betreut
```
