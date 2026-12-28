```mermaid
stateDiagram-v2

           [*] --> angeboten

    state angeboten {
        [*] --> frei
        frei --> gebucht : buchen
        gebucht --> frei : stornieren
        frei --> gesperrt : sperren
        gesperrt --> frei : freigeben
    }

    angeboten --> abgesagt : sprechstunde absagen
    gebucht --> wahrgenommen : Beginn erreicht
    frei --> verfallen : Beginn erreicht
    gesperrt --> verfallen : Beginn erreicht

    abgesagt --> [*]
    wahrgenommen --> [*]
    verfallen --> [*]
```