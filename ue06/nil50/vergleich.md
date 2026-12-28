# Von Hand und mit dem Agenten — Terminplaner für die THM



## Aufgabe 1 — Use-Case-Diagramm



- Der Agent hat die Anwendungsfälle genauer aufgeteilt. Zusätzlich hat er den Anmeldedienst des Rechenzentrums und die Prüfung der Anmeldung als eigenen Anwendungsfall dargestellt. Die Warteliste wurde mit extend an das Buchen geknüpft. Die Benachrichtigungen wurden ebenfalls berücksichtigt.

**Meine Korrektur in `usecase.puml`:**
Ich habe den Anwendungsfall „Sprechstunde ansehen“ ergänzt, weil dieser in meiner Handzeichnung und in der Beschreibung des Terminplaners vorkommt.



## Aufgabe 2 — Aktivitätsdiagramm

Der Agent hat den Buchungsablauf mit zwei Swimlanes und drei parallelen Aktionen erstellt. Anschließend habe ich den Agenten angewiesen, einen Wartelisten-Zweig einzubauen, wenn keine freien Zeitfenster mehr verfügbar sind. Im `git diff` habe ich die Ergänzung überprüft.


**Die Änderung um die Warteliste:**

Der Agent hat einen zusätzlichen Zweig ergänzt. Wenn keine freien Zeitfenster verfügbar sind, kann sich die Studentin auf die Warteliste setzen lassen.




## Aufgabe 3 — Klassendiagramm

| Verstoß | ohne Regeln | mit Regeln |
|---|---:|---:|
| künstliche Schlüssel | 0 | 0 |
| technische statt fachlicher Datentypen | 0 | 0 |
| Erfundenes (Attribute, Klassen, Operationen) | 0 | 0 |
| fehlende oder abweichende Multiplizitäten | 0 | 0 |
| Assoziation statt Komposition | 0 | 0 |

**Was die Regeln behoben haben und was nicht:**

Das Klassendiagramm erfüllte bereits alle 19 Modellierungsregeln. Deshalb gab es weder vor noch nach der Anwendung der Regeln Verstöße. Die Regeln haben die Anforderungen konkretisiert und die Prüfung nachvollziehbar gemacht.

### Meine Regeln für Datenmodelle

* Nur fachlich genannte Klassen und Attribute verwenden.
* Keine künstlichen Schlüssel hinzufügen.
* Fachliche statt technische Datentypen verwenden.
* Keine Operationen im Datenmodell.
* Jede Assoziation mit Multiplizitäten versehen.
* Gemeinsame Eigenschaften in einer Oberklasse zusammenfassen.
* Komposition verwenden, wenn Teile mit dem Ganzen gelöscht werden.

## Aufgabe 4 — Zustandsdiagramm

Der Agent hat mein Zustandsdiagramm im Plan-Modus geprüft und Verbesserungsvorschläge gemacht. Ich habe die Stornierungsbedingung präzisiert: Eine Stornierung ist mindestens zwei Stunden vor Beginn möglich. Die Änderungen habe ich selbst vorgenommen. Die Prüfung erfolgte im Plan-Modus. Der Agent hat keine Dateien verändert.

## Ein System, vier Sichten

<!-- Vor der nächsten Vorlesung. -->

### Was kommt mehrfach vor?

| Element | Use-Case | Aktivität | Klassen | Zustand |
|---|---|---|---|---|
| Student/in | Akteur | Swimlane, Aktion | Student | — |
| Lehrperson | Akteur | — | Lehrperson | — |
| Sprechstunde | Use-Case: ansehen | Aktion: auswählen | Sprechstunde | — |
| Zeitfenster | Use-Case: buchen | Aktion: auswählen und prüfen | Zeitfenster | Frei, Gebucht, Gesperrt |
| Buchung | Use-Case: buchen, stornieren | Aktion: eintragen | Buchung | — |

### Wo passt es nicht zusammen?

- Im Use-Case-Diagramm wird die Warteliste dargestellt. Im Klassendiagramm gibt es dafür keine eigene Klasse.
- Im Zustandsdiagramm werden die Zustände eines Zeitfensters genauer dargestellt als in den anderen Diagrammen.

### Aus „Zeitfenster“ wird „Termin“

**Stellen:** In `usecase.puml`, `aktivitaet.puml`, `klassen.md` und `zustand.md` müsste „Zeitfenster“ durch „Termin“ ersetzt werden.
