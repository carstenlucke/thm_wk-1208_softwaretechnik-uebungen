# Von Hand und mit dem Agenten — Terminplaner für die THM


## Aufgabe 1 — Use-Case-Diagramm

- *Akteure:* In beiden Bildern gibt es die gleichen vier Akteure: Lehrende, Studierende, Sekretariate (im Code Sekretariat) und den Anmeldedienst des Rechenzentrums. Beim Anmeldedienst steht zusätzlich externes System.
- *Use Cases:* Ich habe Sprechstunde anlegen, Sprechstunde absagen, Zeitfenster buchen, Buchung stornieren, Auf Warteliste setzen lassen, Buchung als iCal herunterladen und Anmeldung prüfen gezeichnet. Der Agent hat Anmelden als eigenen Use Case dazu gemacht. Nachrichten bei Absagen oder Stornierungen fehlen bei beiden als eigener Use Case.
- *Beziehungen include / extend:* Auf meinem Blatt steht include zwischen Zeitfenster buchen und Anmeldung prüfen. Der Agent nutzt include zu Anmelden bei Anlegen, Buchen, Stornieren und Absagen und macht die Warteliste mit extend beim Buchen.

*Meine Korrektur in usecase.puml:* Ich habe in usecase.puml Sekretariat zu Sekretariate geändert, weil es auf meinem Blatt und im Text so steht.

## Aufgabe 2 — Aktivitätsdiagramm

<!-- Schritt 4: Was stimmte am Diagramm des Agenten nicht, und was haben
     Sie verbessert? -->

- * *Reihenfolge und Struktur:* Im Diagramm vom Agenten stimmt die Reihenfolge genau mit dem Text überein (erst anmelden, dann freie Zeitfenster anzeigen). Auf meinem Blatt habe ich die freien Zeitfenster schon ganz oben rechts gezeichnet.
* *Verzweigungen und Rückweg:* Der Agent schließt jede Verzweigung sauber mit einer Raute ab und führt den Pfeil bei „inzwischen vergeben“ klar zurück zu den freien Zeitfenstern. 
* *Gleichzeitige Aktionen:* Beide Diagramme zeigen die drei Aktionen am Ende parallel (Bestätigung schicken, Lehrperson benachrichtigen, Zeitfenster vermerken). Der Agent nutzt dafür saubere Balken (Gabelung und Vereinigung) und ergänzt noch den Schritt „Die Buchung ist abgeschlossen“.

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
