# Von Hand und mit dem Agenten — Terminplaner für die THM

<!-- Aufgaben 1 bis 4 des Übungsblatts und „Vor der nächsten Vorlesung“.
     Ersetzen Sie jedes „…“ durch Ihre Angabe und fügen Sie so viele
     Zeilen hinzu, wie Sie benötigen. Löschen Sie die Kommentare, sobald
     Sie fertig sind. -->

## Aufgabe 1 — Use-Case-Diagramm
In meiner Skizze hatte ich ein Use Case mit der Bezeichnung "15min Zeitfenster" und im Agenten Diagramm fehlt dies bzw taucht nicht als eigener Use Case auf. Dafür gibt es im Agenten Diagramm einen zusätzlichen Use Case mit "Anmeldung prüfen".
Anmeldedienst ist ein Akteuer.
In meiner Skizze habe ich keine Pfeile, aber im Agenten Diagramm gibt es Pfeile bis auf Anmeldedienst

- …

**Meine Korrektur in `usecase.puml`:** …
Ich hab die gerichtete Assoziation von Anmeldung mit Hochschulkonto zu Anmeldung prüfen zu einer binäre Assoziation geändert, weil bei einer gerichtete Assoziation kann Anmeldung prüfen das Ergebnis der Prüfung nicht zurück an Anmeldung mit Hochschukkonto schicken. Jetzt kann eine korrekte Anmeldung zurück gemeldet werden.

## Aufgabe 2 — Aktivitätsdiagramm
In meiner Skizze wird die Verzweigung "Angemeldet" nicht wieder zusammengeführt, sprich der "Nein" Pfad endet somit beim "Hochschulkonto" in die Sackgasse. Die letzten drei Schritte nutzen den falschen Kreis und laufen dirket ins Ziel, stattdessen müsste man einen schwarzen Balken vorne und hinter verwenden, sodass die drei Schritte gleichzeitig passieren können.

**Die Änderung um die Warteliste:** …
Der Agent hat nur das eingetragen was verlangt wurde. Die Verzweigung ist korrekt 

## Aufgabe 3 — Klassendiagramm

<!-- Schritte 4 und 7: Zahl der Verstöße je Art, ohne und mit Ihren
     Regeln. -->

| Verstoß | ohne Regeln | mit Regeln |
|---|---|---|
| künstliche Schlüssel | 0 | 0 |
| technische statt fachlicher Datentypen | 0 | 0 |
| Erfundenes (Attribute, Klassen, Operationen) | 2 | 2|
| fehlende oder abweichende Multiplizitäten | 0 | 0 |
| Assoziation statt Komposition |0| 0 |

**Was die Regeln behoben haben und was nicht:** Er hat Klassen erfunden 

### Meine Regeln für Datenmodelle
 - Nutze Attribute, die nur im Text stehen und erfinde keine künstliche IDs
 - Verwende für alle Attribute passende Datentypen
 - Schreib die genaue Muliplizität am Ende jeder Verbindungslinie
 - Zeichne nur Klassen und Verbindungen , die wieklich in der Beschreibung genannt wurden 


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
