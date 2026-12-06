# Von Hand und mit dem Agenten — Terminplaner für die THM


## Aufgabe 1 — Use-Case-Diagramm

- *Akteure:* In beiden Bildern gibt es die gleichen vier Akteure: Lehrende, Studierende, Sekretariate (im Code Sekretariat) und den Anmeldedienst des Rechenzentrums. Beim Anmeldedienst steht zusätzlich externes System.
- *Use Cases:* Ich habe Sprechstunde anlegen, Sprechstunde absagen, Zeitfenster buchen, Buchung stornieren, Auf Warteliste setzen lassen, Buchung als iCal herunterladen und Anmeldung prüfen gezeichnet. Der Agent hat Anmelden als eigenen Use Case dazu gemacht. Nachrichten bei Absagen oder Stornierungen fehlen bei beiden als eigener Use Case.
- *Beziehungen include / extend:* Auf meinem Blatt steht include zwischen Zeitfenster buchen und Anmeldung prüfen. Der Agent nutzt include zu Anmelden bei Anlegen, Buchen, Stornieren und Absagen und macht die Warteliste mit extend beim Buchen.

*Meine Korrektur in usecase.puml:*
 Ich habe in usecase.puml Sekretariat zu Sekretariate geändert, weil es auf meinem Blatt und im Text so steht.

## Aufgabe 2 — Aktivitätsdiagramm


 * *Reihenfolge und Struktur:* Im Diagramm vom Agenten stimmt die Reihenfolge genau mit dem Text überein (erst anmelden, dann freie Zeitfenster anzeigen). Auf meinem Blatt habe ich die freien Zeitfenster schon ganz oben rechts gezeichnet.
* *Verzweigungen und Rückweg:* Der Agent schließt jede Verzweigung sauber mit einer Raute ab und führt den Pfeil bei „inzwischen vergeben“ klar zurück zu den freien Zeitfenstern. 
* *Gleichzeitige Aktionen:* Beide Diagramme zeigen die drei Aktionen am Ende parallel (Bestätigung schicken, Lehrperson benachrichtigen, Zeitfenster vermerken). Der Agent nutzt dafür saubere Balken (Gabelung und Vereinigung) und ergänzt noch den Schritt „Die Buchung ist abgeschlossen“.

**Die Änderung um die Warteliste:** …

Wenn kein Zeitfenster mehr frei ist, bietet der Terminplaner die Warteliste an. Wenn die Studentin annimmt, kommt sie auf die Warteliste und der Ablauf endet.

## Aufgabe 3 — Klassendiagramm


| Verstoß | ohne Regeln | mit Regeln |
|---|---|---|
| künstliche Schlüssel | 0| 0 |
| technische statt fachlicher Datentypen | 0 | 0 |
| Erfundenes (Attribute, Klassen, Operationen) | 1| 1 |
| fehlende oder abweichende Multiplizitäten | 5 | 2 |
| Assoziation statt Komposition | 1 | 0 |

**Was die Regeln behoben haben und was nicht:**
 Die Regeln haben id, technische Typen und die Komposition behoben, aber Vererbung und einige Details weichen noch ab.
 
### Meine Regeln für Datenmodelle
- Nutze nur Klassen, Attribute und Beziehungen aus Beschreibung 3 (ohne Methoden und ohne id).
- Nutze fachliche Typen (wie Kennung, Name, Datum, Uhrzeit, Raum, Zeitpunkt, Anliegen, Studiengang) statt String, int oder Date.
- Schreibe an beide Seiten jeder Beziehung Multiplizitäten (z. B. 1, 0..1, 1..*, 0..*).
- Nutze eine Komposition (ausgefüllte Raute) zwischen Sprechstunde und Zeitslot.



## Aufgabe 4 — Zustandsdiagramm

<!-- Schritt 5: jede Abweichung, welche der Agent gemeldet hat, mit Ihrem
     Urteil (berechtigt / nicht berechtigt) und einem Satz Begründung. -->

| Abweichung laut Agent | Urteil | Begründung |
|---|---|---|
| Fehlende Guard-Bedingung [bis zwei Stunden vor Beginn] am Übergang gebucht --> frei : stornieren (Beschreibung 4, ue06/fall.md, Z. 55–56; UML-Notation) | berechtigt | Ohne den Guard erlaubt das Modell das Stornieren auch noch innerhalb der letzten zwei Stunden vor Beginn, was Beschreibung 4 widerspricht. |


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
