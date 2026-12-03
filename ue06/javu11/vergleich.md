# Von Hand und mit dem Agenten — Terminplaner für die THM


## Aufgabe 1 — Use-Case-Diagramm

### Erfundenes/ Fehlendes
- Der Agent hat mehr AKteure und Use Cases aufegführt, wobei das das Meiste übereinstimmt. Die Ergänzungen des Agenten sind sinnvoll

### indlude & extend
- die Funktionen wurde richtig genutzt, ebenso gibt es einen extension point, wobei dieser als sprechblase neben dem Use Case modellliert ist.

### Anmeldediesnt als Akteur oder Use Case
- der Anmeldedienst wurde asl Akteur modelliert


**Meine Korrektur in `usecase.puml`:** …
- Die Notiz für den extension point soll unter dem Use Case aufgeführt werden.

## Aufgabe 2 — Aktivitätsdiagramm

- Ich konnte keiner Fehler entdecken. Der Agent hat nahc der Anmeldung ein weiteres Gateway hinzugefügt, das ich vergessen habe.

**Die Änderung um die Warteliste:** …

Ja der Agenthat nur das ergänzt, was beschrieben war. Auffällig ist nur, dass der Prozess nachdem ein Student auf der Warteliste steht, beendet wird. Der Termin kann dadurch nie als gebucht angezeigt werden.

## Aufgabe 3 — Klassendiagramm


| Verstoß | ohne Regeln | mit Regeln |
|---|---|---|
| künstliche Schlüssel | 0 | 0 |
| technische statt fachlicher Datentypen | 8 | 0 |
| Erfundenes (Attribute, Klassen, Operationen) | 0 | 0 |
| fehlende oder abweichende Multiplizitäten | 1 | 0 |
| Assoziation statt Komposition | 0 | 0 |

**Was die Regeln behoben haben und was nicht:** …
- Multiplizität von Lehrende zu Skereteriat angepasst: Stimmt jetzt so, da mind jeder Lehrende betreut wird.
- tehnische Typen mit den fachlichen Bezeichnungen angepasst: Stimmt so

### Meine Regeln für Datenmodelle

- Verwende nur Klassen, Attribute und Beziehungen, die in der fachlichen Beschreibung genannt werden.
- Verwende keine künstlichen Schlüssel wie `id`, wenn sie nicht ausdrücklich in der Beschreibung vorkommen.
- Verwende fachliche Datentypen wie `Kennung`, `Name`, `Datum`, `Uhrzeit`, `Raum` und `Zeitpunkt` statt technischer Typen wie `String`, `int` oder `date`.
- Übernimm alle beschriebenen Attribute mit ihren fachlichen Datentypen.
- Stelle alle Beziehungen zwischen Klassen entsprechend der Beschreibung dar.
- Gib jeder Beziehung die korrekten Multiplizitäten gemäß der fachlichen Beschreibung.
- Verwende eine Komposition, wenn ein Objekt aus Teilen besteht, die mit dem Ganzen gelöscht werden.
- Stelle Vererbungen nur dann dar, wenn sie fachlich beschrieben sind.
- Füge keine nicht beschriebenen Operationen hinzu.


## Aufgabe 4 — Zustandsdiagramm

| Abweichung laut Agent | Urteil | Begründung |
|---|---|---|
| Guard am Übergang gebucht -> frei : stornieren fehlt | berechtigt | Die Bedingung, dass man nur zwei Stunden vorher buchen kann, hat in der Grafik gefehlt |
| Übergang gesperrt -> frei mit dem Ereignis freigegeben fehlt| berechtigt | Der Rückweg von gesperrt nach frei hat in der Grafik gefehlt |
| Übergang gesperrt -> verfallen : Beginn erreicht fehlt | berechtigt | Der Prozessschritt hat in der Grafik gefehlt |


## Ein System, vier Sichten


### Was kommt mehrfach vor?

| Element | Use-Case | Aktivität | Klassen | Zustand |
|---|---|---|---|---|
| Zeitfenster | Use Case | Aktivität | Klasse | System |
| Lehrperson | Akteur | - | Klasse | - |
| Schüler | Akteur | Partition | Klasse | - |
| Buchung | Use Case | Aktivität | Klasse | indirekt als Zustand |


### Wo passt es nicht zusammen?

- Die Lehrperson wird im AKtivitätsdiagramm nicht genannt
- Das Zustandsdiagramm lässt die Aktuere (Schüler, Lehrende) und das Hochschulkonto weg
- Das Zeitfenster ist im Zustanddiagramm ein übergeordnetes System und wird im USe Case Diagramm al Teil einzelner USe Cases genannt

### Aus „Zeitfenster“ wird „Termin“

**Stellen:** 1 in Zustand
**Stellen:** 3 in Use Case
**Stellen:** 3 in Aktivität
**Stellen:** 1 in Zustandsdiagramm
