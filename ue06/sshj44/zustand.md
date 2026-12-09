```mermaid
stateDiagram-v2
    [*] --> angelegt
    angelegt --> angeboten
    state angeboten {
        [*] --> frei
        gesperrt --> frei : freigeben
        frei --> gesperrt : sperren
        frei --> gebucht : buchen
        gebucht --> frei : stornieren [>2h vor BEGINN]
    }
    angeboten --> abgesagt : absagen
    gebucht --> wahrgenommen : [BEGINN]
    gesperrt --> verfallen : [BEGINN]
    frei --> verfallen : [BEGINN]
    abgesagt --> [*]
    wahrgenommen --> [*]
    verfallen --> [*]
```