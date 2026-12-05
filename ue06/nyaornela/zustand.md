```mermaid
stateDiagram-v2
    [*] --> frei

    frei --> gebucht : Buchen
    gebucht --> frei : Storniert
    frei --> gesperrt : Sperren
    gesperrt --> frei : Freigeben

    frei --> abgesagt : Sprechstunde absagen
    gesperrt --> abgesagt : Sprechstunde absagen
    gebucht --> abgesagt : Sprechstunde absagen

    gebucht --> wahrgenommen : Beginn erreicht
    frei --> verfallen : Beginn erreicht

    abgesagt --> [*]
    wahrgenommen --> [*]
    verfallen --> [*]
    