```mermaid
stateDiagram-v2
    [*] --> frei
    frei --> gebucht : buchen
    gebucht --> frei : stornieren[min. 2 Stunden vor Beginn]
    frei --> gesperrt : sperren
    gesperrt --> frei : freigeben
    frei --> abgesagt : absagen
    gesperrt --> abgesagt : absagen
    gebucht --> abgesagt : absagen
    gebucht --> wahrgenommen : wahrnehmen [Beginn erreicht]
    frei --> verfallen : verfallen [Beginn erreicht]
    gesperrt --> verfallen : verfallen [Beginn erreicht]

    abgesagt --> [*]
    wahrgenommen --> [*]
    verfallen --> [*]
```