# Von Hand und mit dem Agenten — Terminplaner für die THM

<!-- Aufgaben 1 bis 4 des Übungsblatts und „Vor der nächsten Vorlesung“.
     Ersetzen Sie jedes „…“ durch Ihre Angabe und fügen Sie so viele
     Zeilen hinzu, wie Sie benötigen. Löschen Sie die Kommentare, sobald
     Sie fertig sind. -->

## Aufgabe 1 — Use-Case-Diagramm

<!-- Schritt 5: Was hat der Agent anders gemacht als Sie? Achten Sie auf
     Erfundenes und Fehlendes, Use-Case oder Schritt, «include» und
     «extend», den Anmeldedienst. -->

- Im Agentendiagramm fehlte die Möglichkeit, sich beim Buchen auf eine Warteliste setzen zu lassen.

**Meine Korrektur in `usecase.puml`:**  
Ich habe „Auf Warteliste setzen“ als Erweiterung von „Zeitfenster buchen“ mit `<<extend>>` ergänzt.


<!-- Schritt 6: was Sie selbst im Text geändert haben und warum. -->

## Aufgabe 2 — Aktivitätsdiagramm

- Der ursprüngliche Ablauf berücksichtigte nicht den Fall, dass kein freies Zeitfenster mehr verfügbar ist.
- Die Verfügbarkeitsprüfung nach der Auswahl eines Zeitfensters war bereits vorhanden.

**Die Änderung um die Warteliste:**  
Der Agent ergänzte nach der Anzeige der freien Zeitfenster eine Entscheidung, ob ein freies Zeitfenster verfügbar ist. Wenn keines verfügbar ist, kann die Studentin wählen, ob sie auf die Warteliste gesetzt werden möchte. Bei Zustimmung trägt der Terminplaner sie ein; anschließend endet der Ablauf. Bei Ablehnung endet er ebenfalls. Der bisherige Buchungsablauf bleibt unverändert.

## Aufgabe 3 — Klassendiagramm

| Verstoß | ohne Regeln | mit Regeln |
|---|---:|---:|
| künstliche Schlüssel | 0 | 0 |
| technische statt fachlicher Datentypen | 0 | 0 |
| Erfundenes (Attribute, Klassen, Operationen) | 0 | 0 |
| fehlende oder abweichende Multiplizitäten | 0 | 0 |
| Assoziation statt Komposition | 0 | 0 |

**Was die Regeln behoben haben und was nicht:**  
Das erste Klassendiagramm enthielt bereits keine Verstöße gegen die Modellierungsregeln. Die Regeln führten deshalb zu keinen inhaltlichen Änderungen im zweiten Diagramm.

### Meine Regeln für Datenmodelle

- Verwende nur Klassen, die sich aus der Aufgabenbeschreibung ergeben.
- Ergänze keine künstlichen Schlüssel oder nicht genannten Attribute.
- Verwende fachliche Datentypen statt technischer Standardtypen.
- Verwende keine Operationen im Datenmodell.
- Stelle gemeinsame Eigenschaften durch Vererbung dar, wenn mehrere Klassen diese gemeinsam besitzen.
- Gib bei jeder Assoziation die Multiplizitäten an beiden Enden an.
- Verwende Komposition, wenn ein Teilobjekt mit seinem Ganzen gelöscht wird.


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
