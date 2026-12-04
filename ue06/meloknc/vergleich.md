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

<!-- Schritte 4 und 7: Zahl der Verstöße je Art, ohne und mit Ihren
     Regeln. -->

| Verstoß | ohne Regeln | mit Regeln |
|---|---|---|
| künstliche Schlüssel | … | … |
| technische statt fachlicher Datentypen | … | … |
| Erfundenes (Attribute, Klassen, Operationen) | … | … |
| fehlende oder abweichende Multiplizitäten | … | … |
| Assoziation statt Komposition | … | … |

**Was die Regeln behoben haben und was nicht:** …

### Meine Regeln für Datenmodelle

<!-- Schritt 5: knapp und eindeutig, als Liste. Der Agent liest diesen
     Abschnitt in Schritt 6. -->

- Die Attribute einer Klasse besitzen Datentypen. Diese Datentypen müssen technisch sein. Zum Beispiel hat das Attribut Name den Datentyp String.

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
