# Von Hand und mit dem Agenten — Terminplaner für die THM



## Aufgabe 1 — Use-Case-Diagramm

<Das Use-Case von Opencode hat die für die Termine kein Datum,Beginn,Ende oder Ort festgelegt. Des Weiteren wurde nur include und kein Extend genutzt. Außerdem werden Lehrende nicht benachrichtigt wenn etwas gebucht oder abgesagt wurde.



**Meine Korrektur in `usecase.puml`:** …

UC_Anlegen ..> UC_Inhalt : <<include>>
usecase "beinhaltet Datum,Ort,Beginn,Ende" as UC_Inhalt


## Aufgabe 2 — Aktivitätsdiagramm

Außer andere Beschriftungen und anderen Design, wurde die gleiche modellierung gewählt. jede verzweigung führt zum ende und es gibt keinen "toten" Zweig. Vereinigungen wurden fall nützlich gewählt.

- …

**Die Änderung um die Warteliste:** D

Das Diagramm prüft nach dem Anzeigen, ob noch Zeitfenster frei sind. Wenn nicht, bietet der Terminplaner der Studentin die Warteliste an. Nimmt sie das Angebot an, wird sie eingetragen und der Ablauf endet. Die übrigen Buchungsschritte bleiben unverändert.

## Aufgabe 3 — Klassendiagramm

<!-- Schritte 4 und 7: Zahl der Verstöße je Art, ohne und mit Ihren
     Regeln. -->

| Verstoß | ohne Regeln | mit Regeln |
|---|---|---|
| künstliche Schlüssel 0 | 0 |
| technische statt fachlicher Datentypen |0| 0 |
| Erfundenes (Attribute, Klassen, Operationen) |0| 0 |
| fehlende oder abweichende Multiplizitäten | o | 0 |
| Assoziation statt Komposition | 0 | 0 |

**Was die Regeln behoben haben und was nicht:** …

### Meine Regeln für Datenmodelle

Benutze ausschließlich fachlicher Datentypen und erstelle keine Ids oder Attribute welche nicht explizit genannt werden. Achte auf Multiplizotäten und Assosiatzionen.

- …

## Aufgabe 4 — Zustandsdiagramm

<
| Abweichung laut Agent | Urteil | Begründung |
|Start Zustand "frei"|ist gemacht|Habe eigentlich einen Start festgelegt|
|Übergang bei bucehn fehlt| hoffentlich gemacht| Ist auf Papaier eingetragen und so wie ich es lese in Zustand.md auch|
|2 Studnen vorher als in eckigen klammern|fehler|ist auf papier gemacht und nicht richtig notiert worden, wird korrigiert|
|sperren und freigeben nicht in abgesagt|falsch erkannt|Wurde auf Papier und dort gemacht|

## Ein System, vier Sichten

<!-- Vor der nächsten Vorlesung. -->

### Was kommt mehrfach vor?

| Element | Use-Case | Aktivität | Klassen | Zustand |
|---|---|---|---|---|
| … | … | … | … | … |

<!-- Je Zelle: unter welchem Namen und in welcher Form das Element dort
     vorkommt (Akteur, Use-Case, Aktion, Klasse, Zustand …), oder „—“. -->

### Wo passt es nicht zusammen?

- …

### Aus „Zeitfenster“ wird „Termin“

**Stellen:** … in … Dateien
