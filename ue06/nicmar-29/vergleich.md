# Von Hand und mit dem Agenten — Terminplaner für die THM


## Aufgabe 1 — Use-Case-Diagramm

- Der Agent hat aus Benachrichtigung (an Lehrende / Studierende) zwie verschiedene Use Cases gemacht
- Der Agenet hat eine Beziehung zwischen Anmelden und jedem Use Case gemacht, der in einer Art die Sprechstunden ändert (anlegen, stornieren, absagen)

**Meine Korrektur in `usecase.puml`:** …


- nach der Korrektur gibt es nur noch einen Use Case für alle Benachrichtigungen
## Aufgabe 2 — Aktivitätsdiagramm



- der code hat nach dem Joinen die Buchung nicht abgeschlossen
  - nach der Änderung wurde eine neue Aktionen nach dem Join eigeführt mit "Buchung abschließen"
- Bei jeder Verzweigung wurde die Bedingung in der Raute geschrieben und nicht auf den Pfeilen selbst
  - nach der Änderung stehen die Bedingungen auf den Pfeilen in eckigen Klammern

**Die Änderung um die Warteliste:** …


- Der Agent hat was verlangt war hinzugefügt, aber zuerst hatte es einige Fehler
- die Verzweigung annehmen und nicht annehmen war falsch und bei nicht annehmen war es danach nicht mit einem Endknoten verknüft. 
- Diese Fehler wurde am Ende verbessert und jetzt ist die Verzweigung richtig und nicht annehmen ist mit einem Endknoten verknüpft
## Aufgabe 3 — Klassendiagramm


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

- Entitätstypen: Zentrale Begriffe der Anwendung
- Beziehungstypen: Verknüpfen Entitätstypen mit Kardinalitäten
- Attribute beschreiben Entitätstypen
- pro Attribut einen fachlichen Datentyp
- 

## Aufgabe 4 — Zustandsdiagramm


| Abweichung laut Agent | Urteil | Begründung |
|---|---|---|
| Startzustand soll zu frei führen nicht zu angeboten | ja | in der Beschreibung steht dass nach dem Anlegen der Fenster in den Zustand frei geht |
|kein Startübergang im zusammengesetzen Zustand |ja |Zeilen 5-11 sind vom Start unerreichbar |
|trigger in Zeile 12 soll freigeben heißen nicht freigegeben|ja| freigegeben ist eher ein Zustand als ein Trigger|
|Beginn erreicht ist nicht als Zeitereignis notiert| nein| Zeitereignisse mit when(...) und after (...) sind nicht nötig


## Ein System, vier Sichten

<!-- Vor der nächsten Vorlesung. -->

### Was kommt mehrfach vor?

| Element | Use-Case | Aktivität | Klassen | Zustand |
|---|---|---|---|---|
| Zeitfenster | Zeitfenster buchen | Zeitfenster buchen | zeitfenster |  |
|Buchung|Zeitfenster buchen|Buchung eintragen|Buchung| gebucht|
|freie Zeitfenster||freie Fenster zeigen|| frei|
Sekretariat| Sekretariat ||Sekretariat||
Anmeldung| anmelden| mit Hochschulkonto anmelden|||
 Absagen|sprechstunde absagen| | |abgesagt|

<

### Wo passt es nicht zusammen?

- im use case diagramm kommt der Anmeldediesnt vor der die Anmeldung durchführt, aber im Aktivitätsdiagramm wird dieser Akteur nicht miteinbezogen 
- im Klassendiagramm kommt der Anmeldedienst ebenfalls nicht vor

### Aus „Zeitfenster“ wird „Termin“

**Stellen:** 9 in 3 Dateien
