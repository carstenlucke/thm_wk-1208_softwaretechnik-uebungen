```mermaid
stateDiagram-v2
    [*] --> Sprechstunde
    state Sprechstunde {
        [*] --> anlegen
        anlegen --> frei
        frei --> gesperrt : sperren
        gesperrt --> frei : freigegeben
        gebucht --> frei : stornieren [ bis 2h vor beginn]
        frei  --> gebucht : buchen
        gebucht --> wahrgenommen : 
    }
   
   Sprechstunde --> [*]
```