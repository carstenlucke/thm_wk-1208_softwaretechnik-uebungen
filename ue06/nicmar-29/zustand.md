```mermaid
stateDiagram-v2
[*] --> angeboten
state angeboten {
    [*] --> frei
    frei --> gebucht : buchen
    frei --> gesperrt : sperren
    frei --> verfällt : Beginn erreicht
    gebucht --> frei : stornieren [min. 2h vor Beginn]
    gebucht --> wahrgenommen : Beginn erreicht
    gesperrt --> verfällt: Beginn erreicht
    gesperrt --> frei : freigegeben
}
frei --> abgesagt : absagen
gesperrt --> abgesagt : absagen
gebucht --> abgesagt : absagen
abgesagt --> [*]
verfällt -->[*]
wahrgenommen --> [*]