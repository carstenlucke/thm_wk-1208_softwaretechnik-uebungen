@startuml
title Zustände eines Zeitfensters

[*] --> frei : anlegen

state angeboten {
  frei --> gebucht : buchen
  gebucht --> frei : stornieren
  frei --> gesperrt : sperren
  gesperrt --> frei : freigeben
}

angeboten --> abgesagt : Sprechstunde absagen

gebucht --> wahrgenommen : Beginn erreicht
frei --> verfallen : Beginn erreicht
gesperrt --> verfallen : Beginn erreicht

abgesagt --> [*]
wahrgenommen --> [*]
verfallen --> [*]
@enduml