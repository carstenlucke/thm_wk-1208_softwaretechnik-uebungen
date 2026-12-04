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


| Verstoß | ohne Regeln                        | mit Regeln |
|---|------------------------------------|------------|
| künstliche Schlüssel | 0                                  | 0          |
| technische statt fachlicher Datentypen | 0                                  | 0          |
| Erfundenes (Attribute, Klassen, Operationen) | 0                                  | 0          |
| fehlende oder abweichende Multiplizitäten | 1 (bzw. 2 mit Studierende–Buchung) | 0 (bzw. 1) |
| Assoziation statt Komposition | 0                                  | 0          |

**Was die Regeln behoben haben und was nicht:**

Der Agent hat schon ohne Regeln ein gutes Klassendiagramm erstellt. Durch Regel 4 wurde die Multiplizität bei „mehrere Lehrende“ korrigiert, da dort genauer festgelegt wurde, wie „mehrere“ zu verstehen ist. Wie viele Buchungen eine Studentin haben kann, steht nicht eindeutig in der Beschreibung. Das konnten auch die Regeln nicht klären. Insgesamt haben die Regeln nur wenig verändert, da vieles vorher schon richtig war.

#### Meine Regeln für Datenmodelle

- Verwende nur Schlüssel und Attribute, die in der Beschreibung genannt werden.
- Verwende fachliche Datentypen wie `Datum`, `Uhrzeit` oder `Name` statt technischer wie `String`, `int` oder `DateTime`.
- Übernimm nur Klassen und Attribute, die sich aus der Beschreibung ergeben; ein Datenmodell enthält keine Operationen.
- Leite die Multiplizitäten genau aus dem Text ab, z. B. „genau einer“ → `1`, „höchstens einer“ → `0..1`, „beliebig viele“ → `0..*`, „mindestens einer“ bzw. „mehrere“ → `1..*`, und achte darauf, dass sie auf der richtigen Seite stehen.
- Verwende eine Komposition, wenn ein Objekt von einem anderen abhängig ist und mit diesem gelöscht wird; die gefüllte Raute steht dabei am Ganzen.

## Aufgabe 4 — Zustandsdiagramm


| Abweichung laut Agent | Urteil | Begründung |
|---|---|---|
| `at(Beginn)` ist keine UML-Notation für Zeitereignisse (Zeilen 20–22) | berechtigt | `at(…)` gibt es weder in der UML noch in den Folien zu V04; dort werden Übergänge mit „Ereignis [Bedingung] / Effekt“ beschriftet, daher habe ich es durch „Beginn erreicht“ ersetzt. |
| Bedingung `[mindestens 2h vor Beginn]` ist umgangssprachlich (Zeile 12) | nicht berechtigt | Auch in den Folien stehen Bedingungen in natürlicher Sprache (z. B. `[Kunde entleihberechtigt]`), und die Bedingung gibt Beschreibung 4 („nur bis zwei Stunden vor Beginn“) korrekt wieder. |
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
