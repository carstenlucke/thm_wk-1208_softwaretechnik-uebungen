# Von Hand und mit dem Agenten — Terminplaner für die THM

## Aufgabe 1 — Use-Case-Diagramm

- Insgesamt beinhalten meine Zeichnung, als auch die Zeichnung des Agenten die grundlegenden Use-cases. Jedoch zeigt meine Zeichnung einige Schwächen bezüglich der Assoziationen. Außerdem habe ich Missverständnisse bezüglich, wann eine Funktion ein eigener Use-case oder ein Extension-point eines Use-cases ist. 
Aber die Akteuere haben wir beide identisch, denn den Anmeldedienst haben wir beide als Akteur.
- Die include Verbindung der use-cases zur Anmeldung fehlt bei meiner Zeichnung.
- ich habe zu viele extension points in meiner Zeichnung.
- ich habe zusätzlich den use-case --Gültigkeit prüfen-- nach Anmeldung.
- beim Usecase.puml fehlt die Verbindung von Lehrer zu Zeitfenster buchen, denn auch Lehrernde sollten Sprechstunden mit dem Sekretariat buchen können.


**Meine Korrektur in `usecase.puml`:** …

Ich habe die Assoziation Lehrende --> UC_Buchen hinzugefügt denn, auch Lehrende haben die Möglichkeit Sprechstunden zu buchen, die vom Sekretariat angelegt wurde.



## Aufgabe 2 — Aktivitätsdiagramm

- Der Agent benutzt --bereits angemeldet-- als eigene Aktivität, obwohl das nur eine Bedingung ist. 
- Der Agent beginnt das Aktivitätsdiagramm mit --Sprechstunde auswählen-- und überprüft erst dann, ob der Student bereits angemeldet ist. Um eine Sprechstunde auswählen zu können, muss bereits eine Anmeldung stattgefundne haben, weswegen das Diagramm mit der Anmeldung starten muss.
- Ich habe die Aufteilung zwischen Student und Terminplaner in meinem Diagramm markiert, während der Agent es aufgeteilt hat.
- Jede Verzweiguung wird zusammengeführt. 
Der Rückweg „ist inzwischen vergeben“ führt an die richtige Stelle.
„zugleich“ ist als Gabelung mit Vereinigung gezeichnet und wird mit ,,Buchung abschließen" beendet.
- …

**Die Änderung um die Warteliste:** …

Der Agent hat nur ergänzt, was verlangt war und hat die Verzweigung richtig ausgeführt.
Die Warteliste wird angeboten, sobald kein Zeitfenster mehr verfügbar ist, nimmt der Student es an, wird er auf die Wrateliste gesetzt, wenn nicht dann wird der Vorgang beendet.

## Aufgabe 3 — Klassendiagramm



| Verstoß | ohne Regeln | mit Regeln |
|---|---|---|
| künstliche Schlüssel |0 | 0 |
| technische statt fachlicher Datentypen |12 |0 |
| Erfundenes (Attribute, Klassen, Operationen) | 0 |  0|
| fehlende oder abweichende Multiplizitäten | 0| 0 |
| Assoziation statt Komposition | 0 | 0 |

**Was die Regeln behoben haben und was nicht:** …
Die Regel hat die Datentypen der Attribute richtig eingesetzt. Den Rest der Regeln hat der Agent korrekt bearbeitet.

### Meine Regeln für Datenmodelle

- Die Attribute einer Klasse besitzen Datentypen. Diese Datentypen müssen technisch sein. Zum Beispiel hat das Attribut Name den Datentyp String.

## Aufgabe 4 — Zustandsdiagramm

<!-- Schritt 5: jede Abweichung, welche der Agent gemeldet hat, mit Ihrem
     Urteil (berechtigt / nicht berechtigt) und einem Satz Begründung. -->

| Abweichung laut Agent | Urteil | Begründung |
|---|---|---|
|1. Übergang „sperren“ fehlt (frei → gesperrt). |wahr| ich habe diesen Zustandübergang nicht eingebaut|
|2. gesperrt ist dadurch unerreichbar.|wahr| ich hätte gesperrt als Endzustand meines Diagramms nehmen sollen, ich habe stattdessen nur den Endknoten betrachtet|
|3. Die Storno-Bedingung ist inhaltlich nicht ausgedrückt.|falsch|Meine Bedingung ist ausreichend|
|4. Die drei Endzustände erhalten ein erfundenes Ereignis „beendet“.|wahr|ich habe den Endzustand falsch interpretiert|
|5. Bedingungen stehen in geschweiften Klammern statt in eckigen.|falsch|Die geschweiften Klamemrn waren in der Übung vorgegeben als Bedingungssyntax|
|6. Die Bedingungen sind in Mermaid gar keine Guards.|wahr|Ich habe die Syntax Missverstanden|
|7. „Beginn erreicht“ ist als Trigger nicht als Zeit-/Änderungsereignis notiert.|falsch|auch hier ist die Bedingung [Beginn erreicht] verstaändlich|
|8. Transition-Labels nennen den Zielzustand statt des auslösenden Ereignisses.|wahr|Ich hatte schwierigkeiten dabei zu unterscheiden zwischen Zustand und Übergangslabels, weil die Handlung mit dem Zustand sehr ähnlich sind|
|9. Doppelung von Trigger und Zielzustand.|wahr|Ich habe die Synatx falsch interpretiert|
## Ein System, vier Sichten



### Was kommt mehrfach vor?

| Element | Use-Case | Aktivität | Klassen | Zustand |
|---|---|---|---|---|
|Lehrer| Akteur| Akteur| Klasse | Akteuer |
|Student| Akteur| Akteur| Klasse| Akteuer|
|Anliegen| -| Aktion| Attribut| -|
|iCal-Datei| extension-point| Aktion|-|-|
|Zeitfenster| Use-Case| Aktion| Klasse|zusammengesetzter Zusand|


### Wo passt es nicht zusammen?

- Ein Klassendiagramm geht mir einem Use-Case eigentlich sehr gut einher, denn in einem Klassendiagramm gibt es Akteuere die Operationen ausführen, genau so wie in einem Use-case Diagramm. Jedoch wird es mit dem Zustandsdiagramm etwas komplizierter, weil hier die Aktuere nicht eindeutig gekennzeichnet sind.. In einem Aktivitätsdiagramm sind auch die Bezihungen nicht eindeutig erkennbar, wie es zum Beispiel bei den Klassendiagramm der Fall ist.

### Aus „Zeitfenster“ wird „Termin“

**Stellen:** 12 in 3 Dateien.
