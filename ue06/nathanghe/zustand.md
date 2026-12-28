# Zustandsdiagramm — Zeitfenster


```mermaid
stateDiagram-v2
    [*] --> Angeboten

    state Angeboten {
        [*] --> Frei

        Frei --> Gebucht : buchen
        Gebucht --> Frei : stornieren [mindestens 2h vor Beginn]

        Frei --> Gesperrt : sperren
        Gesperrt --> Frei : freigeben
    }

    Angeboten --> Abgesagt : Sprechstunde absagen

    Gebucht --> Wahrgenommen : Beginn erreicht
    Frei --> Verfallen : Beginn erreicht
    Gesperrt --> Verfallen : Beginn erreicht

    Abgesagt --> [*]
    Wahrgenommen --> [*]
    Verfallen --> [*]
```