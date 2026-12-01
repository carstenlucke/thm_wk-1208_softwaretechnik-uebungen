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

<!-- Schritte 4 und 7: Zahl der Verstöße je Art, ohne und mit Ihren
     Regeln. -->

| Verstoß | ohne Regeln | mit Regeln |
|---|---|---|
| künstliche Schlüssel | 0 | 0 |
| technische statt fachlicher Datentypen | 8 | 0 |
| Erfundenes (Attribute, Klassen, Operationen) | 0 | 0 |
| fehlende oder abweichende Multiplizitäten | 1 | 0 |
| Assoziation statt Komposition | 0 | 0 |

**Was die Regeln behoben haben und was nicht:** …

### Meine Regeln für Datenmodelle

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

- Multiplizität von Lehrende zu Skereteriat angepasst: Stimmt jetzt so, da mind jeder Lehrende betreut wird.
- tehnische Typen mit den fachlichen Bezeichnungen angepasst: Stimmt so

| Abweichung laut Agent | Urteil | Begründung |
|---|---|---|
| / | / | Der Agent hat die Regeln direkt befolgt und korrekt angewendet |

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
