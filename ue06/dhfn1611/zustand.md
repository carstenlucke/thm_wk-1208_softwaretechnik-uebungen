```mermaid
stateDiagram-v2
    [*] --> Frei : Zeitfenster angelegt

    Frei --> Gebucht : buchen
    Gebucht --> Frei : stornieren [mindestens 2 Stunden vor Beginn]

    Frei --> Gesperrt : Lehrperson sperrt
    Gesperrt --> Frei : Lehrperson gibt frei

    Frei --> Abgesagt : Sprechstunde abgesagt
    Gebucht --> Abgesagt : Sprechstunde abgesagt
    Gesperrt --> Abgesagt : Sprechstunde abgesagt

    Gebucht --> Wahrgenommen : Beginn erreicht
    Frei --> Verfallen : Beginn erreicht
    Gesperrt --> Verfallen : Beginn erreicht
```
