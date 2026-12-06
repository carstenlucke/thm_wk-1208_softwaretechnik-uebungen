# Zustandsdiagramm eines Zeitfensters

Grundlage ist die unveränderte Handzeichnung `hand-zustand.png` und Beschreibung 4 in `ue06/fall.md`.

```mermaid
stateDiagram-v2
    [*] --> angeboten
    state angeboten {
        [*] --> frei
        frei --> gebucht : buchen
        gebucht --> frei : stornieren [jetzt <= Beginn - 2 Stunden]
        frei --> gesperrt : Lehrperson sperrt
        gesperrt --> frei : Lehrperson gibt frei
    }

    angeboten --> abgesagt : Lehrperson sagt Sprechstunde ab
    gebucht --> wahrgenommen : at(Beginn)
    frei --> verfallen : at(Beginn)
    gesperrt --> verfallen : at(Beginn)

    abgesagt --> [*]
    wahrgenommen --> [*]
    verfallen --> [*]
```

Die drei Absagepfeile der Handzeichnung werden durch einen Übergang vom zusammengesetzten Zustand `angeboten` ersetzt. Der Startübergang hat keinen auslösenden Trigger; das Anlegen begründet den Beginn des Lebenszyklus. Die Stornobedingung umfasst auch genau zwei Stunden vor Beginn. `at(Beginn)` bezeichnet das Erreichen des Beginnzeitpunkts des einzelnen Zeitfensters. Die drei abschließenden Zustände führen nur noch zum Endknoten und besitzen keine weiteren fachlichen Übergänge.
