```mermaid
stateDiagram-v2
    [*] --> angeboten
    state angeboten {
        [*] --> frei
        frei --> gebucht : buchen
        gebucht --> frei : stornieren [min. 2 Std. vor Beginn]
        frei --> gesperrt : sperren
        gesperrt --> frei : freigeben
    }
    frei --> verfallen : Beginn erreicht
    gesperrt --> verfallen : Beginn erreicht
    angeboten --> abgesagt : absagen
    gebucht --> wahrgenommen : Beginn erreicht
    abgesagt --> [*]
    wahrgenommen --> [*]
    verfallen --> [*]
```