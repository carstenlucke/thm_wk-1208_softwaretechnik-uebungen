```mermaid
stateDiagram
state Zeitfenster { 
    [*] --> frei
    frei --> gebucht : Student bucht
    frei --> abgesagt : Lehrende sagt ab
    frei --> gesperrt : Lehrende sperrt
    frei --> verfallen : Beginn erreicht
    gebucht --> wahrgenommen : Beginn erreicht 
    gebucht --> abgesagt : Lehrende sagt ab
    gebucht --> storniert : >=2h vor Beginn
    wahrgenommen --> [*]
    storniert --> frei 
    abgesagt --> [*]
    gesperrt --> abgesagt : Lehrende sagt ab
    gesperrt --> verfallen : Beginn erreicht
    gesperrt --> freigegeben : Lehrende gibt frei
    freigegeben --> frei
    verfallen --> [*]


}
```