# Zustandsdiagramm — Zeitfenster

```mermaid
stateDiagram-v2
    [*] --> frei

    state angeboten {
        frei --> gebucht : buchen
        gebucht --> frei : stornieren [mind. 2 h vor Beginn]
        frei --> gesperrt : sperren
        gesperrt --> frei : freigeben
    }

    angeboten --> abgesagt : Sprechstunde absagen

    gebucht --> wahrgenommen : when(Beginn erreicht)
    frei --> verfallen : when(Beginn erreicht)
    gesperrt --> verfallen : when(Beginn erreicht)

    abgesagt --> [*]
    wahrgenommen --> [*]
    verfallen --> [*]
```
