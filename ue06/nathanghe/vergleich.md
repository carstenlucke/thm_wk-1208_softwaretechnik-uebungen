# Von Hand und mit dem Agenten — Terminplaner für die THM

<!-- Aufgaben 1 bis 4 des Übungsblatts und „Vor der nächsten Vorlesung“.
     Ersetzen Sie jedes „…“ durch Ihre Angabe und fügen Sie so viele
     Zeilen hinzu, wie Sie benötigen. Löschen Sie die Kommentare, sobald
     Sie fertig sind. -->

## Aufgabe 1 — Use-Case-Diagramm

* Der Agent hat den Erweiterungspunkt am Pfeil geschrieben. Eigentlich gehört der Erweiterungspunkt in die Ellipse von „Zeitfenster buchen“.
* Der Agent hat Pfeile zwischen den Akteuren und den Use-Cases benutzt. Hier reichen normale durchgezogene Linien ohne Pfeilspitze.
* Der Agent hat „Benachrichtigen“ und „Anmeldung prüfen“ als eigene Use-Cases dargestellt. Man könnte sie auch als einzelne Schritte eines anderen Use-Cases sehen.
* Der Anmeldedienst steht außerhalb des Terminplaners. Das ist richtig, weil er ein externes System ist.

**Meine Korrektur in `usecase.puml`:** Ich habe die Pfeile zwischen den Akteuren und den Use-Cases durch einfache Linien ersetzt, weil zwischen Akteur und Use-Case Informationen in beide Richtungen fließen und die Assoziation daher ungerichtet ist.

## Aufgabe 2 — Aktivitätsdiagramm

* Der Agent hat „Buchung abgeschlossen“ als Aktion dargestellt. Diese ist überflüssig, da der Endknoten bereits zeigt, dass die Buchung abgeschlossen ist.
* Die Frage „Noch nicht angemeldet?“ ist etwas verwirrend. In meinem Entwurf habe ich „Angemeldet?“ verwendet, weil es verständlicher ist.


**Die Änderung um die Warteliste:** Der Agent hat nur den Teil in der Schleife geändert; die bestehenden Aktionen hat er lediglich eingerückt, nicht gelöscht, und für den Weg über die Warteliste einen Endknoten gesetzt. Die neue Verzweigung ist aber nicht ganz richtig eingefügt: Lehnt die Studentin die Warteliste ab, fehlt ein Zweig, und der Ablauf läuft zur Prüfung „Zeitfenster noch frei?“ und ggf. zur Buchung, obwohl kein Zeitfenster gewählt wurde.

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
