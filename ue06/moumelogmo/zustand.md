# Zustandsdiagramm eines Zeitfensters

```mermaid
stateDiagram-v2
    [*] --> angeboten 

    state angeboten {
        [*] --> frei
        frei --> gebucht : buchen
        gebucht --> frei : stornieren [Beginn - aktuelleZeit >= 2h]
        frei --> gesperrt : sperren
        gesperrt --> frei : freigeben
    }

    angeboten --> abgesagt : absagen
    frei --> verfallen : when(Beginn)
    gesperrt --> verfallen : when(Beginn)
    gebucht --> wahrgenommen : when(Beginn)
```