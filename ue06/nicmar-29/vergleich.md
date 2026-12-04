# Von Hand und mit dem Agenten — Terminplaner für die THM

<!-- Aufgaben 1 bis 4 des Übungsblatts und „Vor der nächsten Vorlesung“.
     Ersetzen Sie jedes „…“ durch Ihre Angabe und fügen Sie so viele
     Zeilen hinzu, wie Sie benötigen. Löschen Sie die Kommentare, sobald
     Sie fertig sind. -->

## Aufgabe 1 — Use-Case-Diagramm

- Der Agent hat aus Benachrichtigung (an Lehrende / Studierende) zwie verschiedene Use Cases gemacht
- Der Agenet hat eine Beziehung zwischen Anmelden und jedem Use Case gemacht, der in einer Art die Sprechstunden ändert (anlegen, stornieren, absagen)

**Meine Korrektur in `usecase.puml`:** …

<!-- Schritt 6: was Sie selbst im Text geändert haben und warum. -->
- nach der Korrektur gibt es nur noch einen Use Case für alle Benachrichtigungen
## Aufgabe 2 — Aktivitätsdiagramm

<!-- Schritt 4: Was stimmte am Diagramm des Agenten nicht, und was haben
     Sie verbessert? -->

- der code hat nach dem Joinen die Buchung nicht abgeschlossen
  - nach der Änderung wurde eine neue Aktionen nach dem Join eigeführt mit "Buchung abschließen"
- Bei jeder Verzweigung wurde die Bedingung in der Raute geschrieben und nicht auf den Pfeilen selbst
  - nach der Änderung stehen die Bedingungen auf den Pfeilen in eckigen Klammern

**Die Änderung um die Warteliste:** …

<!-- Schritt 7: Hat der Agent nur ergänzt, was verlangt war? Ist die neue
     Verzweigung richtig eingefügt? -->
- Der Agent hat was verlangt war hinzugefügt, aber zuerst hatte es einige Fehler
- die Verzweigung annehmen und nicht annehmen war falsch und bei nicht annehmen war es danach nicht mit einem Endknoten verknüft. 
- Diese Fehler wurde am Ende verbessert und jetzt ist die Verzweigung richtig und nicht annehmen ist mit einem Endknoten verknüpft
## Aufgabe 3 — Klassendiagramm

<!-- Schritte 4 und 7: Zahl der Verstöße je Art, ohne und mit Ihren
     Regeln. -->

| Verstoß | ohne Regeln | mit Regeln |
|---|---|---|
| künstliche Schlüssel | 0| 0 |
| technische statt fachlicher Datentypen | 0 | 0 |
| Erfundenes (Attribute, Klassen, Operationen) | 0 | 0 |
| fehlende oder abweichende Multiplizitäten | 0 | 1 |
| Assoziation statt Komposition | 0 | 0 |

**Was die Regeln behoben haben und was nicht:** 

da das Diagramm ohne Regeln fast perfekt erstellt wurde, gab es danach nicht viele Änderungen. 

### Meine Regeln für Datenmodelle

<!-- Schritt 5: knapp und eindeutig, als Liste. Der Agent liest diesen
     Abschnitt in Schritt 6. -->

- Entitätstypen: Zentrale Begriffe der Anwendung
- Beziehungstypen: Verknüpfen Entitätstypen mit Kardinalitäten
- Attribute beschreiben Entitätstypen
- pro Attribut einen fachlichen Datentyp
- 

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
