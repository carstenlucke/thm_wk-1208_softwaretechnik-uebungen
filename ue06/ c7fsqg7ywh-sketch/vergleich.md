# Von Hand und mit dem Agenten — Terminplaner für die THM

<!-- Aufgaben 1 bis 4 des Übungsblatts und „Vor der nächsten Vorlesung“.
     Ersetzen Sie jedes „…“ durch Ihre Angabe und fügen Sie so viele
     Zeilen hinzu, wie Sie benötigen. Löschen Sie die Kommentare, sobald
     Sie fertig sind. -->

## Aufgabe 1 — Use-Case-Diagramm

<!-- Schritt 5: Was hat der Agent anders gemacht als Sie? Achten Sie auf
     Erfundenes und Fehlendes, Use-Case oder Schritt, «include» und
     «extend», den Anmeldedienst. -->

- Bei mir fehlen die Akteure "Sekreteriat" und "Anmeldedienst des Rechenzentrums". Alle Assoziationen dieser Akteure fehlen somit. Bei "Studierende" fehlt die Assoziationen um sich mit dem Hochschulkonton anzumelden. Bei den Lehreden fehlt, dass sie selber Termine anlegen können und auch dass sie sich anmelden. Der Agent hat das Zeitenster von 15 min anders verstanden als ich. Der Extends Pfeil des Agenten zeigt in die falsche Richtung. Bei mir ist der Anmeldedienst ein Use-Case, bei ihm ein Akteur.

**Meine Korrektur in `usecase.puml`:** Ich habe JoinWaitlist <.. BookSlot : <<extend>>\n[ausgebucht] verändert, damit der Pfeil in die andere Richtung zeigt.

<!-- Schritt 6: was Sie selbst im Text geändert haben und warum. -->

## Aufgabe 2 — Aktivitätsdiagramm

<!-- Schritt 4: Was stimmte am Diagramm des Agenten nicht, und was haben
     Sie verbessert? -->

- Die Spaltung der Pfade nachdem geprüft wurde ob der Termin noch frei ist wurde falsch zusammengefühgt und muss bei "Buchung eintragen" wieder zusammengefügt werden und nicht danach.

**Die Änderung um die Warteliste:** Der Agent hat alles passend umgesetzt.

<!-- Schritt 7: Hat der Agent nur ergänzt, was verlangt war? Ist die neue
     Verzweigung richtig eingefügt? -->

## Aufgabe 3 — Klassendiagramm

<!-- Schritte 4 und 7: Zahl der Verstöße je Art, ohne und mit Ihren
     Regeln. -->

| Verstoß | ohne Regeln | mit Regeln |
|---|---|---|
| künstliche Schlüssel | 0 | 0 |
| technische statt fachlicher Datentypen | 0 | 0 |
| Erfundenes (Attribute, Klassen, Operationen) | 0 | 0 |
| fehlende oder abweichende Multiplizitäten | 1 | 0 |
| Assoziation statt Komposition | 0 | 0 |

**Was die Regeln behoben haben und was nicht:** Die Regeln haben die fehlende beziehungsweise zu allgemeine Multiplizität bei der Betreuung korrigiert: Das Sekretariat betreut keine Lehrperson oder mehrere, also `0..*` auf Seiten der Lehrperson. Die Komposition zwischen Sprechstunde und Zeitfenster war bereits richtig und wurde beibehalten. Es wurden weder künstliche Schlüssel noch erfundene Elemente oder technische Datentypen eingefügt.

### Meine Regeln für Datenmodelle

- Verwende nur Klassen, Attribute und Assoziationen, die in der Aufgabenbeschreibung genannt sind.
- Verwende keine künstlichen Schlüssel wie `id` oder `nummer`, wenn die Beschreibung keinen solchen Schlüssel nennt.
- Verwende für Attribute fachliche Datentypen wie `Kennung`, `Name`, `Datum`, `Uhrzeit`, `Raum` oder `Zeitpunkt`; verwende keine technischen Datentypen wie `string`, `int` oder `date`.
- Verwende keine Operationen in einem Datenmodell.
- Gib jede Assoziation mit korrekten Multiplizitäten an beiden Enden an.
- Modelle die Zugehörigkeit eines Zeitfensters zu einer Sprechstunde als Komposition, da das Zeitfenster mit der Sprechstunde gelöscht wird.

## Aufgabe 4 — Zustandsdiagramm

<!-- Schritt 5: jede Abweichung, welche der Agent gemeldet hat, mit Ihrem
     Urteil (berechtigt / nicht berechtigt) und einem Satz Begründung. -->

| Abweichung laut Agent | Urteil | Begründung |
|---|---|---|
| Absagen ist auch im Zustand „verfallen“ möglich. | Berechtigt | Eine Sprechstunde kann nur abgesagt werden, solange das Zeitfenster frei, gebucht oder gesperrt ist; „verfallen“ gehört nicht dazu. |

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
