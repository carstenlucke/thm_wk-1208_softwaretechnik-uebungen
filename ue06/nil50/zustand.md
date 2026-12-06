# Zustandsdiagramm — Zustände eines Zeitfensters

Zustandsmodell nach Beschreibung 4 in [`../fall.md`](../fall.md).

```mermaid
stateDiagram-v2
    [*] --> Frei : Sprechstunde angelegt

    Frei --> Gebucht : buchen [Zeitfenster noch frei]
    Gebucht --> Frei : stornieren [mindestens zwei Stunden vor Beginn]
    Frei --> Gesperrt : sperren [Lehrende]
    Gesperrt --> Frei : freigeben [Lehrende]

    Frei --> Abgesagt : Sprechstunde absagen
    Gebucht --> Abgesagt : Sprechstunde absagen
    Gesperrt --> Abgesagt : Sprechstunde absagen

    Gebucht --> Wahrgenommen : Beginn erreicht
    Frei --> Verfallen : Beginn erreicht
    Gesperrt --> Verfallen : Beginn erreicht

    Abgesagt --> [*]
    Wahrgenommen --> [*]
    Verfallen --> [*]
```

## Erläuterung

- **Start:** Ein Zeitfenster ist nach dem Anlegen frei.
- **Buchen und Stornieren:** Aus `Frei` wird durch Buchen `Gebucht`, durch
  Stornieren wieder `Frei`. Stornieren ist nur bis zwei Stunden vor Beginn
  möglich; danach bleibt das Zeitfenster `Gebucht`, bis der Beginn erreicht
  ist. Ein gesperrtes Zeitfenster lässt sich nicht buchen, sondern erst
  wieder freigeben.
- **Sperren und Freigeben:** Nur Lehrende dürfen ein freies Zeitfenster
  sperren und wieder freigeben.
- **Absagen:** Solange das Zeitfenster angeboten wird — also in `Frei`,
  `Gebucht` oder `Gesperrt` —, kann die Lehrperson die ganze Sprechstunde
  absagen. Das Zeitfenster ist dann `Abgesagt`.
- **Beginn erreicht:** Ein gebuchtes Zeitfenster gilt als `Wahrgenommen`,
  ein freies oder gesperrtes verfällt.
- **Endzustände:** `Abgesagt`, `Wahrgenommen` und `Verfallen` ändern sich
  nicht mehr und haben keine ausgehenden Übergänge.
