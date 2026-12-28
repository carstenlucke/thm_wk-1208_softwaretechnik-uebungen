# Zustandsdiagramm — Zeitfenster

Zustände eines Zeitfensters im Terminplaner nach Beschreibung 4.

```mermaid
stateDiagram-v2
    [*] --> frei

    frei --> gebucht : buchen
    gebucht --> frei : stornieren [bis zwei Stunden vor Beginn]

    frei --> gesperrt : sperren
    gesperrt --> frei : wieder freigeben

    frei --> abgesagt : Sprechstunde absagen
    gebucht --> abgesagt : Sprechstunde absagen
    gesperrt --> abgesagt : Sprechstunde absagen

    gebucht --> wahrgenommen : Sprechstunde Beginnt
    frei --> verfallen : Sprechstunde verfällt
    gesperrt --> verfallen : Sprechstunde verfällt

    wahrgenommen --> [*]
    verfällt --> [*]
```


