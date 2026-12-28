stateDiagram-v2
    [*] --> frei
    frei --> gebucht : gebucht
    gebucht --> frei : storniert {2 Stunden vor Beginn}
    gebucht --> wahrgenommen : wahrgenommen {Beginn erreicht}
    gesperrt --> frei : freigegeben
    frei --> verfallen : {Beginn erreicht}
    gesperrt --> verfallen : {Beginn erreicht}
    frei --> abgesagt : abgesagt
    gebucht --> abgesagt : abgesagt
    gesperrt --> abgesagt : abgesagt
    verfallen --> [*] : beendet
    abgesagt --> [*] : beendet
    wahrgenommen --> [*] : beendet