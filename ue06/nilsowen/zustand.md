```mermaid
stateDiagram-v2
    [*] --> angeboten : anlegen
    state angeboten {
        [*] --> frei
        frei --> gebucht : buchen
        gebucht --> frei : stornieren [bis 2 Std. vor Beginn]
        frei --> gesperrt : sperren
        gesperrt --> frei : freigeben
    }
    angeboten --> abgesagt : Sprechstunde absagen
    gebucht --> wahrgenommen : Beginn erreicht
    frei --> verfallen : Beginn erreicht
    gesperrt --> verfallen : Beginn erreicht
    abgesagt --> [*]
    wahrgenommen --> [*]
    verfallen --> [*]
```
