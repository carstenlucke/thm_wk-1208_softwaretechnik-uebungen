# Von Hand und mit dem Agenten — Terminplaner für die THM

<!-- Aufgaben 1 bis 4 des Übungsblatts und „Vor der nächsten Vorlesung“.
     Ersetzen Sie jedes „…“ durch Ihre Angabe und fügen Sie so viele
     Zeilen hinzu, wie Sie benötigen. Löschen Sie die Kommentare, sobald
     Sie fertig sind. -->

## Aufgabe 1 — Use-Case-Diagramm

Erfundenes und Fehlendes: Der Agent hat keine zusätzlichen Akteure oder Use-Cases erfunden. Die wesentlichen Funktionen aus Beschreibung 1 sind sowohl in meiner Zeichnung als auch im Diagramm des Agenten enthalten.


Use-Case oder Schritt: Der Agent hat einzelne Handlungsschritte, wie die Auswahl eines Zeitfensters oder die Eingabe des Datums, nicht als eigenständige Use-Cases modelliert.


«include» und «extend»: Die Beziehungen stimmen weitgehend mit meiner Zeichnung überein. Der Agent hat den Erweiterungspunkt „ausgebucht“ innerhalb des Use-Cases „Zeitfenster buchen“ dargestellt. In meiner Zeichnung steht dessen Bezeichnung außerhalb der Ellipse.


Anmeldedienst: Der Agent hat den Anmeldedienst des Rechenzentrums als externen Akteur modelliert und mit dem Use-Case „Anmelden“ verbunden.



**Meine Korrektur in `usecase.puml`:** 

Ich habe die Verbindung zwischen dem Use-Case
„Anmelden“ und dem externen Anmeldedienst geändert,
um die grafische Anordnung des Diagramms zu verbessern.
Die fachliche Bedeutung der Beziehung bleibt unverändert.

## Aufgabe 2 — Aktivitätsdiagramm

<!-- Schritt 4: Was stimmte am Diagramm des Agenten nicht, und was haben
     Sie verbessert? -->

- …

**Die Änderung um die Warteliste:** …

<!-- Schritt 7: Hat der Agent nur ergänzt, was verlangt war? Ist die neue
     Verzweigung richtig eingefügt? -->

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

- …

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
