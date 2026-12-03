# Von Hand und mit dem Agenten — Terminplaner für die THM

## Aufgabe 1 — Use-Case-Diagramm

- Meine Zeichnung hat vier Akteure: Student, Lehrer, Sekretariat und Anmeldedienst. Der Agent hat ebenfalls diese vier Akteure verwendet, aber teilweise andere Bezeichnungen dafür genommen.
- Ich habe „Zeitfenster buchen“ geschrieben und der Agent hatte zuerst „Sprechstunde buchen“ geschrieben. Ich habe das geändert, weil man laut Beschreibung ein Zeitfenster bucht und nicht die ganze Sprechstunde.
- Der Agent hat das Einteilen der Sprechstunde in 15-Minuten-Zeitfenster als eigenen Use-Case dargestellt.
- Außerdem hat er die Benachrichtigungen bei einer Stornierung und bei einer Absage getrennt dargestellt.
- Die Warteliste, den iCal-Download und die Anmeldung mit dem Hochschulkonto sind in beiden Diagrammen vorhanden.
- Der Agent hat den Anmeldedienst als externen Akteur aufgenommen. Zusätzlich hat er „Mit Hochschulkonto anmelden“ als eigenen Use-Case modelliert und mit mehreren anderen Use-Cases durch `<<include>>` verbunden.
- Die Warteliste ist über `<<extend>>` mit „Zeitfenster buchen“ verbunden. Die Pfeilrichtung ist richtig, da die Warteliste den Buchungsvorgang nur bei einer ausgebuchten Sprechstunde erweitert.
- Der Erweiterungspunkt „ausgebucht“ ist im Diagramm noch nicht ausdrücklich benannt.

**Meine Korrektur in `usecase.puml`:**

Ich habe „Sprechstunde buchen“ in „Zeitfenster buchen“ geändert, weil laut Aufgabenbeschreibung ein freies Zeitfenster und nicht die ganze Sprechstunde gebucht wird.

## Aufgabe 2 — Aktivitätsdiagramm

- In der ersten Version des Agenten waren einige Abläufe doppelt vorhanden. Außerdem wurden unterschiedliche Schreibweisen für die Swimlanes vermischt. Dadurch gab es doppelte Startpunkte und doppelte Aktivitäten. In der überarbeiteten Version wurden diese Fehler beseitigt. Die Swimlanes wurden einheitlich dargestellt und die parallelen Aktionen mit Fork und Join verbunden.

**Die Änderung um die Warteliste:**

Der Agent hat die Warteliste ergänzt. Wenn keine freien Zeitfenster mehr vorhanden sind, wird der Studentin die Warteliste angeboten. Wenn sie annimmt, wird sie auf die Warteliste gesetzt und der Ablauf beendet.

Wenn die Studentin ablehnt, endet der Ablauf im aktuellen Diagramm ebenfalls durch `detach`. Dieser Fall wurde in der Aufgabenbeschreibung nicht genauer beschrieben und ist deshalb eine zusätzliche Modellierungsannahme.

Die Verzweigung ist an der richtigen Stelle eingefügt, weil zuerst geprüft wird, ob noch freie Zeitfenster vorhanden sind.

## Aufgabe 3 — Klassendiagramm

| Verstoß | ohne Regeln | mit Regeln |
|---|---:|---:|
| künstliche Schlüssel | 0 | 0 |
| technische statt fachlicher Datentypen | 12 | 0 |
| Erfundenes (Attribute, Klassen, Operationen) | 0 | 0 |
| fehlende oder abweichende Multiplizitäten | 0 | 0 |
| Assoziation statt Komposition | 0 | 0 |

**Was die Regeln behoben haben und was nicht:**

Die Regeln haben dafür gesorgt, dass der Agent keine technischen Datentypen wie String, Date, Time und DateTime mehr verwendet. Die Zahl dieser Verstöße ist dadurch von 12 auf 0 gesunken.

Allerdings hat der Agent die Datentypen vollständig weggelassen, anstatt fachliche Datentypen wie Kennung, Datum, Uhrzeit und Raum zu verwenden. Die Regel wurde deshalb nicht vollständig umgesetzt.

Künstliche Schlüssel, erfundene Attribute, Klassen und Operationen sowie falsche Multiplizitäten waren bereits im ersten Diagramm nicht vorhanden.

Die Komposition zwischen Sprechstunde und Zeitfenster wurde richtig verwendet, da ein Zeitfenster mit seiner Sprechstunde gelöscht wird.

Eine weitere Auffälligkeit ist die Komposition zwischen Person und Hochschulkonto. Die Beschreibung sagt zwar, dass jede Person ein Hochschulkonto hat, aber nicht, dass dieses mit der Person gelöscht wird. Hier wäre eine normale Assoziation passender.

### Meine Regeln für Datenmodelle

- Verwende ausschließlich Klassen, die in der fachlichen Beschreibung vorkommen oder sich eindeutig daraus ableiten lassen.
- Verwende ausschließlich Attribute, die in der Beschreibung genannt werden.
- Erfinde keine zusätzlichen Attribute, Klassen oder Operationen.
- Verwende keine künstlichen Schlüssel wie `id`.
- Verwende fachliche Datentypen wie Kennung, Name, Titel, Studiengang, Datum, Uhrzeit, Ort und Raum statt technischer Datentypen wie String, int oder date.
- Verwende eine Generalisierung für gemeinsame Eigenschaften von Lehrpersonen und Studierenden.
- Gib bei jeder Assoziation die korrekten Multiplizitäten an beiden Enden an.
- Verwende eine Komposition zwischen Sprechstunde und Zeitfenster, da ein Zeitfenster mit seiner Sprechstunde gelöscht wird.
- Jede Sprechstunde gehört genau einer Lehrperson.
- Jede Sprechstunde besteht aus mindestens einem Zeitfenster.
- Für jedes Zeitfenster gibt es höchstens eine Buchung.
- Verwende keine Operationen im Datenmodell.

## Aufgabe 4 — Zustandsdiagramm

| Abweichung laut Agent | Urteil | Begründung |
|---|---|---|
| Keine Abweichungen festgestellt | entfällt | Der Agent hat keine Fehler gefunden. Das Zustandsdiagramm entspricht der Beschreibung 4. Die Zustände und Übergänge sind korrekt dargestellt. |

## Ein System, vier Sichten

### Was kommt mehrfach vor?

| Element | Use-Case | Aktivität | Klassen | Zustand |
|---|---|---|---|---|
| Studentin | Studierende (Akteur) | Studentin (Partition) | Student (Klasse) | — |
| Lehrperson | Lehrperson (Akteur) | Aktion: Lehrperson benachrichtigen | Lehrperson (Klasse) | — |
| Sekretariat | Sekretariat (Akteur) | — | Sekretariat (Klasse) | — |
| Anmeldedienst | Anmeldedienst (Akteur) | — | — | — |
| Sprechstunde | Sprechstunde anlegen | Sprechstunde auswählen | Sprechstunde (Klasse) | — |
| Zeitfenster | Einteilen und buchen | Anzeigen, auswählen und buchen | Zeitfenster (Klasse) | Frei, gebucht, gesperrt, abgesagt, wahrgenommen, verfallen |
| Buchung | Buchen und stornieren | Buchung eintragen und abschließen | Buchung (Klasse) | — |
| Hochschulkonto | Anmelden | Mit Hochschulkonto anmelden | Hochschulkonto (Klasse) | — |
| Warteliste | Auf Warteliste setzen | Warteliste anbieten und Studentin eintragen | — | — |
| iCal-Datei | Buchung als iCal-Datei herunterladen | Bestätigung mit iCal-Datei versenden | — | — |
| Terminplaner | Systemgrenze | Terminplaner (Partition) | — | — |

### Wo passt es nicht zusammen?

- Die Bezeichnungen für Studierende sind unterschiedlich. Im Use-Case-Diagramm steht „Studierende“, im Aktivitätsdiagramm „Studentin“ und im Klassendiagramm „Student“.
- Die Warteliste kommt im Use-Case- und Aktivitätsdiagramm vor, besitzt aber keine eigene Klasse im Klassendiagramm. Beschreibung 3 nennt sie nicht ausdrücklich als Datenklasse.
- Im handgezeichneten Klassendiagramm sind Kennung und Name Attribute der Person. Der Agent hat dafür eine eigene Klasse Hochschulkonto erstellt. Das ist eine andere Modellierungsentscheidung.
- Im Klassendiagramm ist die Beziehung zwischen Person und Hochschulkonto eine Komposition. Die fachliche Beschreibung sagt allerdings nicht, dass das Hochschulkonto mit der Person gelöscht wird.
- Die iCal-Datei wird im Use-Case-Diagramm als herunterladbare Datei dargestellt, während sie im Aktivitätsdiagramm zusammen mit der Buchungsbestätigung versendet wird. Die beiden Darstellungen beschreiben unterschiedliche Aspekte derselben Funktion.

### Aus „Zeitfenster“ wird „Termin“

**Stellen:** 11 Stellen in 4 finalen Diagrammdateien. Inklusive des ersten Klassendiagramm-Entwurfs sind es 13 Stellen in 5 Dateien.
