# Zustandsdiagramm – Terminplaner

```mermaid
stateDiagram-v2
    [*] --> Frei : anlegen
    Frei --> Gebucht : buchen
    Gebucht --> Frei : stornieren [bis 2 Std. vor Beginn]
    Frei --> Gesperrt : sperren
    Gesperrt --> Frei : freigeben
    Frei --> Verfallen : Beginn erreicht
    Gesperrt --> Verfallen : Beginn erreicht
    Gebucht --> Wahrgenommen : Beginn erreicht
    Frei --> Abgesagt : Sprechstunde absagen
    Gesperrt --> Abgesagt : Sprechstunde absagen
    Gebucht --> Abgesagt : Sprechstunde absagen
```