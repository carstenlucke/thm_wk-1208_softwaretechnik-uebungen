# Von Hand und mit dem Agenten — Terminplaner für die THM

## Aufgabe 1 — Use-Case-Diagramm

Der Agent hat den Anmeldungsschritt weniger ausführlich dargestellt, was besser ist. Bei den Studierenden hat der Agent das Benachrichtigen von Lehrpersonen mit einem include zur Buchung hinzugefügt, was jedoch nicht die Aufgabe der Studierenden, sondern des System ist. Des Weiteren steht das Herunterladen der Buchung als iCal-Datei einzeln, was jedoch ohne vorherige Buchung keinen Sinne rgibt. Beim Sekretariat und den Lehrenden wird nicht klar, dass das Sekretariat für die Lehrenden agiert.

**Meine Korrektur in `usecase.puml`:** …
Runterladen der iCal-Datei als extend, da dies nur bei bestehender Buchung möglich ist.
Lehrperson/ Teilnehmende benachrichten gelöscht, da dies Aufgabe des Programmes ist. 

## Aufgabe 2 — Aktivitätsdiagramm
Das Diagramm war akkurat, ändern musste ich nichts.

**Die Änderung um die Warteliste:** …
Der Agent hat nur das geändert, was gefragt wurde. Der Weg über die Warteliste endet in einem Endknoten. 

## Aufgabe 3 — Klassendiagramm
| Verstoß | ohne Regeln | mit Regeln |
|---|---|---|
| künstliche Schlüssel | 0 | 0 |
| technische statt fachlicher Datentypen | 12 | (12) |
| Erfundenes (Attribute, Klassen, Operationen) | 1 | 0 |
| fehlende oder abweichende Multiplizitäten | 2 | 0 |
| Assoziation statt Komposition | 0 | 0 |

**Was die Regeln behoben haben und was nicht:** …
Die Regeln habe den Fehler in der Multiplizitäten verbessert. Außerdem wurde Person in Nutzer umgewandelt und passender implementiert. 

### Meine Regeln für Datenmodelle
- **Aufbau:** Benutze die Informationen, die im Text gegeben sind. Füge nichts hinzu.
- **Darstellung** Nutze keine technischen Typen wie string, int, oder date. Nutze stattsdessen die dazu passenden alltäglichen, deutsche Begriffe.


## Aufgabe 4 — Zustandsdiagramm

<!-- Schritt 5: jede Abweichung, welche der Agent gemeldet hat, mit Ihrem
     Urteil (berechtigt / nicht berechtigt) und einem Satz Begründung. -->

| Abweichung laut Agent | Urteil | Begründung |
|---|---|---|
| Zustand storniert ist erfunden | Berechtigt | Der Zustand storniert ist nicht wichtig |
| Zustand freigegeben ist erfunden | Berechtigt | Der Zustand ist unwichtig |
| Transition ohne Ereignis, Wächterbedingung nicht in eckigen Klammern (gebucht->storniert) | Berechtigt | Die Bedingung hätte anders dargestellt werden sollen |
| Transition ohne Beschriftung (freigegeben-->frei) | Berechtigt | Der Zustand ist ohenhin überflüssig. |
| Zeitereignisse nicht als Zeitereignis notiert | Berechtigt | Dies hätte besser dargestellt werden können. |
| EInstieg in den zusammengesetzten Zustand fehlt | Berechtigt | Der Start ist im Inneren, was nicht richtig ist. |

## Ein System, vier Sichten

### Was kommt mehrfach vor?

| Element | Use-Case | Aktivität | Klassen | Zustand |
|---|---|---|---|---|
| Lehrende | Akteur | in Aktion | Klasse | in Zustandsübergang |
| Studierende | Akteur | Spalte | Klasse | in Zustandsübergang |
| Sekretariat | Akteur | - | Klasse | - |
| Sprechstunde | - | in Aktion | Klasse | - |
| Zeitfenster | - | in Aktion | Klasse | in Zustandsübergang |
| Buchung | (als Aktivität) | in Aktion | Klasse | (in Zustandsübergang) |


### Wo passt es nicht zusammen?
Im Aktivitätsdiagramm und Klassendiagramm wird eine Buchung beschrieben, im Zustandsdiagramm steht es als Verb. Im Zustandsdiagramm sowie dem Aktivitätsdiagramm fehlt das Sekretariat. Im Aktivitätsdiagramm fehlt das Verfallen der Zeitfenster

### Aus „Zeitfenster“ wird „Termin“

**Stellen:** 4 Mal in 3 Dateien
