# Von Hand und mit dem Agenten — Terminplaner für die THM


## Aufgabe 1 — Use-Case-Diagramm

 -der Gent hat die selben vier Personen wie ich verwendet
 -die Aufteilung in 15 Minuten Zeitfenster wurde von dem Agenten genauer beschrieben
 -Bei der Warteliste hat der Gänz zusätzlich die Bedingung "ausgebucht" angegeben

**Meine Korrektur in `usecase.puml`:** 
Pfeilen weggemacht bei Assoziationen

## Aufgabe 2 — Aktivitätsdiagramm

-die Entscheidungen und die Rückschleife richtig dargestellt
-Bedingungen zur Anmeldung war etwas unübersichtlich formuliert. "Ich hab die zu noch nicht angemeldet? "geändert

**Die Änderung um die Warteliste:** 
Der Agent hat eine zusätzliche Verzweigung nach dem Anzeigen der freien Zeitfenster angefügt bei einer ausgebuchten Sprechstunde können sich studierende auf die Warteliste setzen lassen. 

## Aufgabe 3 — Klassendiagramm


| Verstoß | ohne Regeln | mit Regeln |
|---|---|---|
| künstliche Schlüssel | 0 | 0 |
| technische statt fachlicher Datentypen | 12 | 0 |
| Erfundenes (Attribute, Klassen, Operationen) | 0 | 0 |
| fehlende oder abweichende Multiplizitäten | 0 | 0 |
| Assoziation statt Komposition | 0 | 0 |

**Was die Regeln behoben haben und was nicht:** 
Durch die Regeln wurden die technischen Datentypen durch fachliche Datentypen ersetzt. Die Klassen, Beziehungen und Multiplizitäten sind gleich geblieben. Weitere Verstöße sind mir nicht aufgefallen

### Meine Regeln für Datenmodelle

- Keine zusätzlichen IDs einfügen
- Datentypen verwenden die zum jeweiligen Attribut passen, statt allgemeiner technischer Datentypen
- Nur das verwenden was in der Beschreibung steht
- Darauf achten dass die Multiplizitäten stimmen
- Eine Komposition verwenden, wenn eine Klasse ohne die andere nicht existieren kann

## Aufgabe 4 — Zustandsdiagramm

| Abweichung laut Agent | Urteil | Begründung |
|---|---|---|
| Keine Abweichungen gefunden | – | Alle Zustände Übergänge und Bedingungen entsprechen der Fallbeschreibung |

## Ein System, vier Sichten



### Was kommt mehrfach vor?

| Element | Use-Case | Aktivität | Klassen | Zustand |
|---|---|---|---|---|
| Studierende | Akteur | Swimlane | Klasse | – |
| Lehrperson | Akteur | Benachrichtigung | Klasse | – |
| Zeitfenster | Zeitfenster buchen | Zeitfenster auswählen | Klasse | Modelliertes Objekt |
| Buchung | Zeitfenster buchen | Buchung eintragen | Klasse | Gebucht |
| Sprechstunde | Sprechstunde anlegen | Sprechstunde auswählen | Klasse | Sprechstunde absagen |

### Wo passt es nicht zusammen?

- Die Warteliste kommt im Use-Case- und Aktivitätsdiagramm vor, aber nicht im Klassendiagramm
- Die Stornierungsfrist wird nur im Zustandsdiagramm dargestellt

### Aus „Zeitfenster“ wird „Termin“

**Stellen:** 10 in 3 Dateien
