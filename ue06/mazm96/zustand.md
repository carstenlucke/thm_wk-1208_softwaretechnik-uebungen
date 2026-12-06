
# Zustandsdiagramm eines Zeitfensters

```mermaid
stateDiagram-v2
    [*] --> angeboten

    state angeboten {
        [*] --> frei
        frei --> gebucht : buchen
        gebucht --> frei : stornieren [mindestens 2 Stunden vor Beginn]
        frei --> gesperrt : sperren
        gesperrt --> frei : freigeben
    }

    angeboten --> abgesagt : Sprechstunde absagen
    gebucht --> wahrgenommen : at(Beginn)
    frei --> verfallen : at(Beginn)
    gesperrt --> verfallen : at(Beginn)
    

    abgesagt --> [*]
    wahrgenommen --> [*]
    verfallen --> [*]
```
