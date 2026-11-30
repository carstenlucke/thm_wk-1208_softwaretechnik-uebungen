
```mermaid
stateDiagram-v2
    [*] --> Angeboten

    state Angeboten {
        [*] --> Frei
        Frei --> Gebucht : buchen
Frei --> Gesperrt : sperren
Gebucht --> Frei : stornieren [bis 2 Stunden vor Beginn]
Gesperrt --> Frei : freigeben
  }
Angeboten --> Abgesagt : absagen
Gebucht --> Wahrgenommen : Beginn erreicht
Frei --> Verfallen : Beginn erreicht
Gesperrt --> Verfallen : Beginn erreicht
```
