# Zustandsdiagramm des Terminplaners

```mermaid
stateDiagram-v2
    [*] --> frei
    frei --> gebucht : buchen
    gebucht --> frei : stornieren [>=2h]
    frei --> gesperrt : sperren
    gesperrt --> frei : freigeben
    frei --> abgesagt : absagen
    gebucht --> abgesagt : lehrender sagt ab
    gesperrt --> abgesagt : absagen
    gebucht --> wahrgenommen : zeitlicher Beginn erreicht
    frei --> verfallen : Beginn erreicht
    gesperrt --> verfallen : Beginn erreicht
    abgesagt --> [*]
    wahrgenommen --> [*]
    verfallen --> [*]
```
