# Aufgabe 4 — Zustandsdiagramm

## Zeitfenster-Zustände

```mermaid
stateDiagram-v2
    [*] --> frei: Zeitfenster angelegt
    frei --> gebucht: Buchung
    gebucht --> frei: Stornierung, aber nur bis 2 Stunden vor Beginn
    frei --> gesperrt: Lehrperson sperrt
    gesperrt --> frei: Lehrperson gibt frei
    frei --> abgesagt: Sprechstunde abgesagt
    gebucht --> abgesagt: Sprechstunde abgesagt
    gesperrt --> abgesagt: Sprechstunde abgesagt
    gebucht --> wahrgenommen: Beginn erreicht
    frei --> verfallen: Beginn erreicht
    gesperrt --> verfallen: Beginn erreicht
    
    note right
        abgesagt, wahrgenommen, verfallen sind Endzustände
    end note