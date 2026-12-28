# Von Hand und mit dem Agenten — Terminplaner für die THM

<!-- Aufgaben 1 bis 4 des Übungsblatts und „Vor der nächsten Vorlesung“.
     Ersetzen Sie jedes „…“ durch Ihre Angabe und fügen Sie so viele
     Zeilen hinzu, wie Sie benötigen. Löschen Sie die Kommentare, sobald
     Sie fertig sind. -->

## Aufgabe 1 — Use-Case-Diagramm


- in beiden Darstellungen ist der Anmeldedienst ein Akteure.
- ich habe nicht zwischen include und extend unterschieden
- die Bedingung Sprechstunde ist ausgebucht beim Agent fehlt bei mir.
- der Usecase sich auf die Warteliste setzen ist bei mir vorhanden, aber fehlt beim Agent

**Meine Korrektur in `usecase.puml`:** …

ich habe ein neues usecase definiert, und zwar sich auf die Warteliste setzen und eien Beziehung zwischen diesem Usecase und dem Akteur Studierende erstellt, weil die Studierenden sollen sich, laut der Beschreibung auf eine Warteliste setzen lassen, wenn eine Sprechstunde ausgebucht ist.

## Aufgabe 2 — Aktivitätsdiagramm

- mein Aktivitaetsdiagramm und das des Agents sehen aehnlich aus.
- Bei mir sind die Spalten Studentin und Terminplaner nicht getrennt. Da habe ich die Aufgabenstellung wahrscheinlich nicht ganz richtig verstanden.
- Im Aktivitaetsdiagramm des Agents steht ein Usecase "freie Zeitfenster erneut anzeigen", bei mir aber nicht. Der Rueckweg bei mir fuehrt direkt zu freie Zeitfenster anzeigen. Ohne das zusatzliche Usecase.
 

**Die Änderung um die Warteliste:** 

Der Agent hat nur das ergaenzt, was verlagt war. Die Reihenfolge der Usecases hat sich leicht geändert und die Namen der Usecases auch. Grunsätzlich wurde aber nichts im Ablauf geändert.

## Aufgabe 3 — Klassendiagramm

<!-- Schritte 4 und 7: Zahl der Verstöße je Art, ohne und mit Ihren
     Regeln. -->

| Verstoß | ohne Regeln | mit Regeln |
|---|---|---|
| künstliche Schlüssel | 0 | 0 |
| technische statt fachlicher Datentypen | 0 | 8 |
| Erfundenes (Attribute, Klassen, Operationen) | 3 | 1 |
| fehlende oder abweichende Multiplizitäten | 1 | 5 |
| Assoziation statt Komposition | 1 | 1 |

**Was die Regeln behoben haben und was nicht:** …

### Meine Regeln für Datenmodelle

- keine Sichtbarkeitsmodifikatoren 
- string statt text als Typ
- Hochschulkonto ist keine Klasse
  
  schritt 6 :
Der Agent hat die Sichtbarkeitsmodifikatoren entfernt. Der Datentyp Text wurde durch String ersetzt. Und die Klasse Hochschulkonto wurde auch entfernt. Somit hat der Agent alles gamacht, was in meinen Spielregeln stand.



## Aufgabe 4 — Zustandsdiagramm


| Abweichung laut Agent | Urteil | Begründung |
|---|---|---|
| Rechtschreibung | berechtigt | fehler im Text können manchmal zu Missverständnisse führen |
|verfällt und verfallen sind zwei unterschiedliche Zustände|berechtigt| verfällt ist an sich ein Vorgang oder Übergang, während verfallen ein Zustand ist|


## Ein System, vier Sichten



### Was kommt mehrfach vor?

| Element | Use-Case | Aktivität | Klassen | Zustand |
|---|---|---|---|---|
| zeitfenster | use case | use case | klasse | use case |
|lehrperson | Akteur | Aktion | klasse | Aktion |
|Studierende | Akteur| Klasse | Aktion |
|Sekretariat| Akteur| | Klasse| | |


### Wo passt es nicht zusammen?

- Im Zustandsdiagramm wechselt ein Zeitfenster zwischen Zuständen wie Frei, Gebucht und Abgesagt,aber in Klassendiagramm besitzt Zeitfenster  weder ein Attribut status noch eigene Zeit-Attribute

### Aus „Zeitfenster“ wird „Termin“

**Stellen:** In allen Diagrammen musste dann überall Zeitfenster durch Termin ersetzt werden. und auch in den Dateien Vergleich.md und Zustand.md
