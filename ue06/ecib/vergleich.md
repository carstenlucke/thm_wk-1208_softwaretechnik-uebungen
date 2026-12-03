# Von Hand und mit dem Agenten — Terminplaner für die THM

<!-- Aufgaben 1 bis 4 des Übungsblatts und „Vor der nächsten Vorlesung“.
     Ersetzen Sie jedes „…“ durch Ihre Angabe und fügen Sie so viele
     Zeilen hinzu, wie Sie benötigen. Löschen Sie die Kommentare, sobald
     Sie fertig sind. -->

## Aufgabe 1 — Use-Case-Diagramm

<!-- Schritt 5: Was hat der Agent anders gemacht als Sie? Achten Sie auf
     Erfundenes und Fehlendes, Use-Case oder Schritt, «include» und
     «extend», den Anmeldedienst. -->

- Meine Zeichnung hat vier Akteure: Student, Lehrer, Sekretariat und Anmeldedienst. Der Agent hat auch diese vier Akteure benutzt, aber andere Bezeichnungen dafür genommen.
- Ich habe „Zeitfenster buchen“ geschrieben und der Agent hatte zuerst „Sprechstunde buchen“ geschrieben. Das habe ich geändert, weil man laut Beschreibung ein Zeitfenster bucht und nicht die ganze Sprechstunde.
- Der Agent hat auch das Einteilen der Sprechstunde in 15-Minuten-Zeitfenster als eigenen Punkt dargestellt.
- Außerdem hat er die Benachrichtigungen bei einer Stornierung und bei einer Absage getrennt dargestellt.
- Die Warteliste, den iCal-Download und die Anmeldung mit dem Hochschulkonto sind in beiden Diagrammen vorhanden.
**Meine Korrektur in `usecase.puml`:** …

<!-- Schritt 6: was Sie selbst im Text geändert haben und warum. -->

## Aufgabe 2 — Aktivitätsdiagramm

- In der ersten Version des Agenten waren einige Abläufe doppelt vorhanden. Außerdem wurden unterschiedliche Schreibweisen für die Swimlanes vermischt. Dadurch gab es doppelte Startpunkte und doppelte Aktivitäten. In der überarbeiteten Version wurden diese Fehler beseitigt. Die Swimlanes wurden einheitlich dargestellt und die parallelen Aktionen mit Fork und Join verbunden.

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
