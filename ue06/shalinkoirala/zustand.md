```mermaid
stateDiagram-v2
    [*] --> angeboten

    state angeboten {
        [*] --> Frei
        Frei --> Gebucht : Buchung
        Gebucht --> Frei : Buchung storniert [bis 2 Stunden vor Beginn]
        Frei --> Gesperrt : Lehrperson sperrt
        Gesperrt --> Frei : Lehrperson gibt frei
    }

    angeboten --> Abgesagt : Sprechstunde abgesagt
    Gebucht --> Wahrgenommen : Beginn erreicht
    Frei --> Verfallen : Beginn erreicht
    Gesperrt --> Verfallen : Beginn erreicht

    Abgesagt --> [*]
    Wahrgenommen --> [*]
    Verfallen --> [*]
