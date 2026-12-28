# Von Hand und mit dem Agenten — Terminplaner für die THM

## Aufgabe 1 — Use-Case-Diagramm

- In beiden Diagrammen kommen dieselben vier Akteure vor: Studierende, Lehrende, Sekretariat und Anmeldedienst.
- Der Agent hat zusätzlich die Aufteilung in 15-Minuten-Zeitfenster und die Prüfung der Anmeldung als eigene Use-Cases dargestellt. Diese stehen zwar in der Beschreibung, sind aber eher Teilschritte anderer Anwendungsfälle.
- In meiner Zeichnung habe ich die Anmeldung mit Include-Beziehungen dargestellt. Der Agent hat eine gültige Anmeldung als Vorbedingung angegeben.
- Die Warteliste wurde in beiden Diagrammen als Extend-Beziehung dargestellt. Der Agent hat zusätzlich die Bedingung angegeben, dass die Sprechstunde ausgebucht ist. Ein ausdrücklich benannter Erweiterungspunkt fehlt jedoch.
- Die Benachrichtigungen wurden in beiden Diagrammen als Include-Beziehungen dargestellt.
- In meiner Zeichnung habe ich das Sekretariat mit der Benachrichtigung der Studierenden verbunden. Der Agent hat es richtigerweise mit dem Anlegen einer Sprechstunde verbunden.
- Der Anmeldedienst wurde in beiden Diagrammen als externer Akteur dargestellt.
- Mir sind keine eindeutig erfundenen Funktionen im Diagramm des Agenten aufgefallen.

**Meine Korrektur in `usecase.puml`:** Ich habe beim Use-Case „Freies Zeitfenster buchen“ den Erweiterungspunkt „Verfügbarkeit prüfen“ ergänzt. Der Agent hatte zwar eine Extend-Beziehung mit einer Bedingung eingezeichnet, aber keinen Erweiterungspunkt angegeben. Durch meine Änderung wird deutlicher, an welcher Stelle die Warteliste als Erweiterung eingesetzt werden kann.


## Aufgabe 2 — Aktivitätsdiagramm

- Beide Diagramme enthalten die Bahnen Studentin und Terminplaner.
- Die Verzweigung bei der Anmeldung und die anschließende Zusammenführung wurden in beiden Diagrammen dargestellt.
- In meiner Handzeichnung fehlt der Pfeil zwischen dem Anzeigen der freien Zeitfenster und dem Auswählen eines Zeitfensters. Der Agent hat diesen Pfeil richtig eingezeichnet.
- Bei einem bereits vergebenen Zeitfenster führt der Agent den Ablauf über einen Zusammenführungsknoten zurück zur Anzeige der freien Zeitfenster. In meiner Zeichnung führt der Pfeil direkt zur Aktion zurück.
- Die drei parallelen Aktionen wurden in beiden Diagrammen richtig mit einer Gabelung und einer anschließenden Vereinigung dargestellt.
- Der Agent hat zusätzlich die Aktion „Buchung abgeschlossen“ vor dem Endknoten eingefügt. In meiner Zeichnung folgt der Endknoten direkt nach der Vereinigung.
- Ich habe keine wesentlichen Fehler im Diagramm des Agenten gefunden. Deshalb habe ich das digitale Diagramm unverändert gelassen.

**Die Änderung um die Warteliste:** Mit `git diff` habe ich überprüft, dass der Agent die Warteliste an der richtigen Stelle ergänzt hat. Bei der Ablehnung fehlte jedoch der Verbindungspfeil zum Endknoten. Der Korrekturversuch des Agenten führte zusätzlich zu einem Fehler bei der Anmeldung. Durch das Entfernen des überflüssigen Zeichens und das Ergänzen der Aktion „Warteliste ablehnen“ wurden beide Fehler behoben. Der ursprüngliche Buchungsablauf blieb unverändert.

## Aufgabe 3 — Klassendiagramm

| Verstoß | ohne Regeln | mit Regeln |
|---|---|---|
| künstliche Schlüssel | 0 | 0 |
| technische statt fachlicher Datentypen | 8 | 0 |
| Erfundenes (Attribute, Klassen, Operationen) | 0 | 0 |
| fehlende oder abweichende Multiplizitäten | 0 | 0 |
| Assoziation statt Komposition | 0 | 0 |

**Was die Regeln behoben haben und was nicht:** 

Die Regeln haben die technischen Datentypen behoben. Im zweiten Diagramm werden statt `String`, `Date` oder `Time` fachliche Datentypen wie `Kennung`, `Name`, `Datum`, `Uhrzeit`, `Ort`, `Zeitpunkt`, `Anliegen`, `Bezeichnung` und `Raum` verwendet. Die übrigen Punkte waren bereits im ersten Diagramm korrekt, daher gab es dort keine weiteren Änderungen.

### Meine Regeln für Datenmodelle

- Verwende ausschließlich Klassen und Attribute, die sich aus der fachlichen Beschreibung ableiten lassen.
- Verwende fachliche Datentypen wie Kennung, Name, Uhrzeit oder Raum statt technischer Datentypen wie String oder int.
- Verwende nur fachlich vorgegebene Schlüssel und ergänze keine künstlichen IDs.
- Stelle Assoziationen mit korrekten Multiplizitäten an beiden Enden dar.
- Verwende eine Komposition, wenn Teile mit ihrem Ganzen gelöscht werden.
- Verwende Generalisierungen für gemeinsame Eigenschaften von Klassen.
- Stelle ausschließlich die Daten dar und füge keine Operationen oder Methoden hinzu.

## Aufgabe 4 — Zustandsdiagramm

| Abweichung laut Agent | Urteil | Begründung |
|---|---|---|
| Initialer Übergang auf oberster Ebene fehlt | berechtigt | Der äußere Startknoten fehlt, der in den Zustand angeboten führt. |
| Ereignis am initialen Übergang | berechtigt | Ein initialer Übergang darf laut UML keinen Ereignisauslöser besitzen. |

## Ein System, vier Sichten

### Was kommt mehrfach vor?

| Element | Use-Case | Aktivität | Klassen | Zustand |
|---|---|---|---|---|
| Zeitfenster | Use-Case: Freies Zeitfenster buchen | Aktion: Zeitfenster auswählen | Klasse: Zeitfenster | Modelliertes Objekt |
| Lehrperson | Akteur: Lehrende | Aktion: Lehrperson benachrichtigen | Klasse: Lehrperson | – |
| Studierende | Akteur: Studierende | Bahn: Studentin | Klasse: Studierende | – |
| Buchung | Use-Case: Eigene Buchung stornieren | Aktion: Buchung eintragen | Klasse: Buchung | Zustand: gebucht |
| Sprechstunde | Use-Case: Sprechstunde anlegen | Aktion: Sprechstunde auswählen | Klasse: Sprechstunde | Ereignis: absagen |
| Warteliste | Use-Case: Auf Warteliste setzen lassen | Aktion: Warteliste anbieten | – | – |
| Hochschulkonto | Use-Case: Mit Hochschulkonto anmelden | Aktion: Mit Hochschulkonto anmelden | Klasse: Hochschulkonto | – |
| Sekretariat | Akteur: Sekretariat | – | Klasse: Sekretariat | – |


### Wo passt es nicht zusammen?

- Im Use-Case-Diagramm heißt der Akteur „Studierende“, im Aktivitätsdiagramm „Studentin“ und im Klassendiagramm „Studierende“.
- Die Warteliste kommt im Use-Case- und Aktivitätsdiagramm vor, fehlt aber im Klassendiagramm.
- Die Zustände frei, gebucht, gesperrt, abgesagt, wahrgenommen und verfallen werden im Klassendiagramm nicht durch ein Zustandsattribut des Zeitfensters abgebildet.
- Der Use-Case „Freies Zeitfenster buchen“ heißt im Aktivitätsdiagramm „Ein Zeitfenster buchen“.

### Aus „Zeitfenster“ wird „Termin“

**Stellen:** 13 in 4 Dateien
