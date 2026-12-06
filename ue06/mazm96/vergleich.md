# Von Hand und mit dem Agenten — Terminplaner für die THM

<!-- Aufgaben 1 bis 4 des Übungsblatts und „Vor der nächsten Vorlesung“.
     Ersetzen Sie jedes „…“ durch Ihre Angabe und fügen Sie so viele
     Zeilen hinzu, wie Sie benötigen. Löschen Sie die Kommentare, sobald
     Sie fertig sind. -->

## Aufgabe 1 — Use-Case-Diagramm

<!-- Schritt 5: Was hat der Agent anders gemacht als Sie? Achten Sie auf
     Erfundenes und Fehlendes, Use-Case oder Schritt, «include» und
     «extend», den Anmeldedienst. -->

- Das Diagramm des Agenten weist dieselben vier Akteure auf wie meine Zeichnung. Die Use-Cases sowie die Beziehungen mit „include“ und „extend“ sind klarer dargestellt. Der Erweiterungspunkt für die ausgebuchte Sprechstunde im Agentendiagramm ist jedoch nicht explizit im erweiterten Use-Case angegeben.


Beim Use-Case „Zeitfenster buchen“ habe ich den Erweiterungspunkt „ausgebucht“ hinzugefügt. Auf diese Weise wird deutlicher, in welchem Fall die Wartelistenfunktion den Buchungsvorgang ergänzt.

<!-- Schritt 6: was Sie selbst im Text geändert haben und warum. -->

## Aufgabe 2 — Aktivitätsdiagramm

<!-- Schritt 4: Was stimmte am Diagramm des Agenten nicht, und was haben
     Sie verbessert? -->
- Wie meine Zeichnung umfasst auch das Diagramm des Agenten die beiden Bahnen „Studentin“ und „Terminplaner“. Die Verzweigungen und der Rückweg wurden vom Agenten in einem bereits reservierten Zeitfenster klarer dargestellt. Die drei gleichzeitig ablaufenden Aktionen sind ebenfalls deutlich durch Gabelung und Vereinigung erkennbar.

**Die Änderung um die Warteliste:** 
Der Agent hat eine neue Verzweigung hinzugefügt, die überprüft, ob noch ein Zeitfenster verfügbar ist. Ist kein Zeitfenster verfügbar, wird der Studentin die Warteliste angeboten. Bei Einwilligung wird sie auf die Warteliste eingetragen und der Vorgang mit `stop` beendet. Im Git-Diff sind die neuen Zeilen als Zugaben zu erkennen.

<!-- Schritt 7: Hat der Agent nur ergänzt, was verlangt war? Ist die neue
     Verzweigung richtig eingefügt? -->

## Aufgabe 3 — Klassendiagramm

<!-- Schritte 4 und 7: Zahl der Verstöße je Art, ohne und mit Ihren
     Regeln. -->

| Verstoß | ohne Regeln | mit Regeln |
|---|---|---|
| künstliche Schlüssel | 0| 0|
| technische statt fachlicher Datentypen | 8| 0|
| Erfundenes (Attribute, Klassen, Operationen) | 1| 1|
| fehlende oder abweichende Multiplizitäten | 1| 0 |
| Assoziation statt Komposition | 0 | 0 |

**Was die Regeln behoben haben und was nicht:** Die Regeln haben die Qualität des Klassendiagramms verbessert. Der Agent verwendet jetzt fachliche Datentypen statt des allgemeinen Typs „Text“. Auch die Multiplizitäten wurden korrigiert. Die Komposition zwischen Sprechstunde und Zeitfenster ist weiterhin richtig dargestellt.

Allerdings hat der Agent nicht alle Regeln befolgt. Das Sekretariat wird weiterhin fälschlich als Unterklasse von Person dargestellt. Außerdem fehlt die Vererbung zwischen Studierende und Person. Die Regel zur Generalisierung wurde somit nicht vollständig umgesetzt.

### Meine Regeln für Datenmodelle

<!-- Schritt 5: knapp und eindeutig, als Liste. Der Agent liest diesen
     Abschnitt in Schritt 6. -->

- Verwende ausschließlich Klassen, Attribute und Beziehungen, die sich aus der Beschreibung ergeben. Erfinde keine zusätzlichen Elemente.
- Verwende keine künstlichen Schlüssel wie id, wenn sie nicht ausdrücklich genannt werden.
- Verwende fachliche Datentypen wie Kennung, Name, Datum, Uhrzeit, Raum und Zeitpunkt statt technischer Typen wie string, int oder date.
- Stelle Lehrende und Studierende als Unterklassen von Person dar. Sekretariat ist keine Unterklasse von Person.
- Gib bei jeder Assoziation die korrekten Multiplizitäten an beiden Enden an.
- Eine Lehrperson bietet 0..* Sprechstunden an. Jede Sprechstunde gehört genau einer Lehrperson.
- Eine Sprechstunde besteht aus 1..* Zeitfenstern. Verwende dafür eine Komposition, da Zeitfenster mit der Sprechstunde gelöscht werden.
- Jedes Zeitfenster hat höchstens eine Buchung. Jede Buchung gehört genau einem Zeitfenster und einer studierenden Person.
- Ein Sekretariat betreut 1..* Lehrende. Jede Lehrperson wird von höchstens einem Sekretariat betreut.
- Verwende keine Operationen, da das Klassendiagramm ein reines Datenmodell darstellen soll.

## Aufgabe 4 — Zustandsdiagramm

<!-- Schritt 5: jede Abweichung, welche der Agent gemeldet hat, mit Ihrem
     Urteil (berechtigt / nicht berechtigt) und einem Satz Begründung. -->

| Abweichung laut Agent | Urteil | Begründung |
|---|---|---|
| Startübergang mit Auslöser „anlegen“ | berechtigt | Ein Übergang vom UML-Startknoten darf keinen auslösenden Trigger haben. Der Anfangszustand wird automatisch betreten. |
| Zeitereignis „Beginn erreicht“ nicht in UML-Notation | berechtigt | Der Beginn ist ein Zeitereignis und sollte mit at(Beginn) dargestellt werden. |

## Ein System, vier Sichten

<!-- Vor der nächsten Vorlesung. -->

### Was kommt mehrfach vor?


| Element | Use-Case | Aktivität | Klassen | Zustand |
|---|---|---|---|---|
| Zeitfenster | Zeitfenster buchen (Use-Case) | Zeitfenster auswählen (Aktion) | Zeitfenster (Klasse) | frei, gebucht, gesperrt (Zustände) |
| Buchung | Buchung stornieren (Use-Case) | Buchung eintragen (Aktion) | Buchung (Klasse) | gebucht (Zustand eines Zeitfensters) |
| Sprechstunde | Sprechstunde anlegen und absagen (Use-Cases) | Sprechstunde auswählen (Aktion) | Sprechstunde (Klasse) | Sprechstunde absagen (Übergang) |
| Lehrperson | Lehrende (Akteur) | Lehrperson benachrichtigen (Aktion) | Lehrende (Klasse) | — |


<!-- Je Zelle: unter welchem Namen und in welcher Form das Element dort
     vorkommt (Akteur, Use-Case, Aktion, Klasse, Zustand …), oder „—“. -->

### Wo passt es nicht zusammen?

- Die Warteliste kommt im Use-Case-Diagramm und im erweiterten Aktivitätsdiagramm vor. Im Klassendiagramm fehlt jedoch eine Klasse zur Verwaltung der Warteliste. Dadurch ist nicht ersichtlich, wie die Wartelisteneinträge gespeichert werden.

- Im Use-Case-Diagramm heißt die Funktion „Zeitfenster buchen“. Im Aktivitätsdiagramm wird derselbe Vorgang durch mehrere Aktionen wie „Zeitfenster auswählen“ und „Buchung eintragen“ beschrieben. Die Bezeichnungen sind unterschiedlich, beziehen sich aber auf denselben Buchungsvorgang.

- Im Klassendiagramm fehlt die Vererbung zwischen Studierende und Person. Außerdem wird Sekretariat fälschlich als Unterklasse von Person dargestellt. Diese Modellierungsfehler erschweren eine einheitliche Darstellung der beteiligten Rollen.

- Das Zustandsdiagramm beschreibt die Zustände eines Zeitfensters, während das Aktivitätsdiagramm den Buchungsablauf zeigt. Beide ergänzen sich, haben aber unterschiedliche Schwerpunkte. Das ist kein Widerspruch.

### Aus „Zeitfenster“ wird „Termin“

**Stellen:** 11 in 4 Dateien

