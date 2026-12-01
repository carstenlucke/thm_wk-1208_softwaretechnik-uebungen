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
| künstliche Schlüssel | … | … |
| technische statt fachlicher Datentypen | … | … |
| Erfundenes (Attribute, Klassen, Operationen) | … | … |
| fehlende oder abweichende Multiplizitäten | … | … |
| Assoziation statt Komposition | … | … |

**Was die Regeln behoben haben und was nicht:** …

### Meine Regeln für Datenmodelle

<!-- Schritt 5: knapp und eindeutig, als Liste. Der Agent liest diesen
     Abschnitt in Schritt 6. -->

- …

## Aufgabe 4 — Zustandsdiagramm

<!-- Schritt 5: jede Abweichung, welche der Agent gemeldet hat, mit Ihrem
     Urteil (berechtigt / nicht berechtigt) und einem Satz Begründung. -->

| Abweichung laut Agent | Urteil | Begründung |
|---|---|---|
| … | … | … |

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
