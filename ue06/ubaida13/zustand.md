# Zustandsdiagramm (Beschreibung 4)

```mermaid
stateDiagram-v2
    [*] --> frei : anlegen

    state "angeboten" as angeboten {
        frei --> gebucht : buchen
        gebucht --> frei : stornieren [bis 2 Stunden vor Beginn]
        frei --> gesperrt : sperren
        gesperrt --> frei : freigeben
    }

    angeboten --> abgesagt : Sprechstunde absagen
    gebucht --> wahrgenommen : Beginn erreicht
    frei --> verfallen : Beginn erreicht
    gesperrt --> verfallen : Beginn erreicht
```
