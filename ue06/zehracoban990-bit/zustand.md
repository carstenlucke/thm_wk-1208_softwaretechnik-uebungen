# Zustandsdiagramm – Zeitfenster

```mermaid
stateDiagram-v2
    direction TB

[*] --> angeboten

    state angeboten {
        [*] --> frei : 
        frei --> gebucht : buchen
        gebucht --> frei : stornieren [jetzt ≤ Beginn − 2 h]
        frei --> gesperrt : sperren
        gesperrt --> frei : freigeben
    }

    angeboten --> abgesagt : absagen
    gebucht --> wahrgenommen : Beginn erreicht
    frei --> verfallen : Beginn erreicht
    gesperrt --> verfallen : Beginn erreicht

    abgesagt --> [*]
    wahrgenommen --> [*]
    verfallen --> [*]
```