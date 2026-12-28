# Von Hand und mit dem Agenten — Terminplaner für die THM

## Aufgabe 1 — Use-Case-Diagramm

- Per se gibt wird im Text nicht vorgeschrieben, dass es einen Akteur "Anmeldedienst" gibt. Logisch gesehen steckt ja aber eine Person dahinter.
- Die iCal Datei sollte für jeden Akteur möglich sein, herunterzuladen. Im Text steht: "Jede Buchung lässt sich [...]", was die einzige Assoziation mit dem Akteur "Studierende" erklärt.
- "Buchung als iCal-Datei herunterladen" sollte meiner Meinung nach als erweiternder Use-Case stehen, mit einem Erweiterungspunkt in "Sprechstunde buchen/(anlegen)". Ist jedoch abhängig von der Perspektive, ob der Download als Teil der Buchung/Anlegung betrachtet wird.
- Ich habe das Sekretariat und die "include"s an der "Anmeldung" vergessen.

**Meine Korrektur in `usecase.puml`:** …

- Zeile 37, 38: "extend" an UC_iCal hinzugefügt. Begründung: Sonst ist mir nichts negatives eingefallen.

## Aufgabe 2 — Aktivitätsdiagramm

- Alles sauber.
- Partitionen werden in den Vorlesungsfolien nicht erklärt.

**Die Änderung um die Warteliste:** …

- Ebenfalls sauber gelöst.
- Der Mangel am Prompt wurde ebenfalls berücksichtigt: Was soll passieren, wenn die Warteliste abgelehnt wird? Logischerweise wird in diesem Fall ein neuer Termin vorgeschlagen. Im Prompt steht aber nichts darüber und der Agent hat die Lücke befriedigend gefüllt.

## Aufgabe 3 — Klassendiagramm

| Verstoß | ohne Regeln | mit Regeln |
|---|---|---|
| künstliche Schlüssel | 0 | - |
| technische statt fachlicher Datentypen | 0 | - |
| Erfundenes (Attribute, Klassen, Operationen) | 0 | - |
| fehlende oder abweichende Multiplizitäten | 0 | - |
| Assoziation statt Komposition | 0 | - |

**Was die Regeln behoben haben und was nicht:** …

### Meine Regeln für Datenmodelle

- Überflüssig, da keine Fehler gefunden und dem vorgegebenen Text entsprechend. Meine Skizze enthält mehr Fehler...

## Aufgabe 4 — Zustandsdiagramm

| Abweichung laut Agent | Urteil | Begründung |
|---|---|---|
| Zustand "angelegt" ist erfunden | legitim | Wie viele Informationen man aus einem Satz liest, ist vom Leser abhängig. Die Beschreibung ist nicht genau genug. |
| [BEGINN] als Ereignis, nicht als Bedingung | legitim | Zeitereignisse sollte man anders notieren. |
| [>2h vor BEGINN] kein boolescher Ausdruck | legitim | Tatsache |

## Ein System, vier Sichten

### Was kommt mehrfach vor?

| Element | Use-Case | Aktivität | Klassen | Zustand |
|---|---|---|---|---|
| Buchung | Use-Case | ganzes Diagramm | Klasse, Assoziation | Zustandsübergang |
| Studi | Akteur | Teil einer Partition | Klasse | Zustandsübergänge |
| Angebot | Use-Case | fehlt (wenn dann Aktivität) | Assoziation | Startzustand |

<!-- Je Zelle: unter welchem Namen und in welcher Form das Element dort
     vorkommt (Akteur, Use-Case, Aktion, Klasse, Zustand …), oder „—“. -->

### Wo passt es nicht zusammen?

- Benachrichtigung beim eintragen einer Buchung an die Lehrkraft wird im Aktivitätsdiagramm dargestellt und scheint sinnvoll. In keinem anderen Diagrammen ist dies zu erkennen.

### Aus „Zeitfenster“ wird „Termin“

**Stellen:** 7 oder 8 in allen Dateien (je nach dem, wie der Zustandsdiagramm benannt wird.)
