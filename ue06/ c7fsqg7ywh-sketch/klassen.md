```mermaid
classDiagram
    class Person {
        <<abstract>>
        kennung
        name
    }
    class Lehrperson {
        titel
    }
    class Studierende {
        studiengang
    }
    class Sekretariat {
        bezeichnung
        raum
    }
    class Sprechstunde {
        datum
        beginn
        ende
        ort
    }
    class Zeitfenster
    class Buchung {
        zeitpunkt
        anliegen
    }

    Person <|-- Lehrperson
    Person <|-- Studierende
    Lehrperson "1" -- "0..*" Sprechstunde : bietet an
    Sprechstunde "1" *-- "1..*" Zeitfenster : besteht aus
    Zeitfenster "1" -- "0..1" Buchung : hat
    Studierende "1" -- "0..*" Buchung : tätigt
    Sekretariat "0..1" -- "1..*" Lehrperson : betreut
```
