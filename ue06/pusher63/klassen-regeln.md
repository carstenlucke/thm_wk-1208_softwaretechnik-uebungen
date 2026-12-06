# Klassendiagramm – regelbasierte Überarbeitung

Grundlage: `ue06/fall.md`, Beschreibung 3. Die zusätzlichen Modellierungsregeln sind in `vergleich.md` dokumentiert.

```mermaid
classDiagram
    class Person {
        +kennung: Hochschulkennung
        +name: Personenname
    }
    class Lehrperson {
        +titel: AkademischerTitel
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
        +zeitpunkt: Buchungszeitpunkt
        +anliegen: Anliegen
    }
    class Sekretariat {
        +bezeichnung: Bezeichnung
        +raum: Raum
    }

    Person <|-- Lehrperson
    Person <|-- Studierende
    Lehrperson "1" -- "0..*" Sprechstunde : bietet an
    Sprechstunde "1" *-- "1..*" Zeitfenster : besteht aus
    Zeitfenster "1" -- "0..1" Buchung : hat
    Studierende "1" -- "0..*" Buchung : tätigt
    Sekretariat "0..1" -- "1..*" Lehrperson : betreut
```

**Hinweis:** Die Klasse `Zeitfenster` erhält keine erfundenen Attribute. Die Zusammensetzung und Lebensdauer sind durch die Komposition beschrieben. Das Sekretariat ist eine Organisationseinheit, keine Unterklasse von `Person`.

Die Hochschulkonto-Angaben stehen direkt an `Person`; ein eigenes Kontoobjekt ist für diese Sicht nicht nötig. „Mehrere Lehrende“ wird als `1..*` (mindestens eine betreute Lehrperson) verstanden, entsprechend der Handzeichnung. Eine streng wörtliche Untergrenze von zwei wäre mit dem Fachbereich zu klären.
