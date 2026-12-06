# Von Hand und mit dem Agenten — Terminplaner für die THM


## Aufgabe 1 — Use-Case-Diagramm

- 1.  Der Agent hat keine zusätzlichen Akteure erfunden. Beide Diagramme enthalten die vier Akteure und die wichtigsten Funktionen.
- 2.  Die Aufteilung in 15-Minuten-Zeitfenster ist eher ein automatischer Schritt und kein eigener Use-Case.
- 3. «include» und «extend»: Beide Diagramme zeigen die Anmeldung als Voraussetzung und die Warteliste mit «extend». Die Bedingung ist, dass die Sprechstunde ausgebucht ist. Die Benachrichtigungen werden mit «include» eingebunden.

**Meine Korrektur in `usecase.puml`:** Ich habe „Buchende benachrichtigen“ in „Gebuchte Studierende benachrichtigen“ umbenannt, damit deutlicher wird, wer benachrichtigt wird.


## Aufgabe 2 — Aktivitätsdiagramm

Der Agent hat die Anmeldung, die Auswahl eines Zeitfensters und die Buchung richtig dargestellt. Die Wiederholung bei einem inzwischen vergebenen Zeitfenster wurde als repeat-Schleife umgesetzt. In meiner Zeichnung gibt es dafür eine zusätzliche Entscheidungsraute, die im Agenten-Diagramm nicht vorhanden ist.

**Die Änderung um die Warteliste:** Der Agent hat eine Verzweigung ergänzt: Wenn kein freies Zeitfenster verfügbar ist, kann sich die Studentin auf die Warteliste setzen lassen. Wenn ein Zeitfenster frei ist, läuft der Buchungsprozess wie zuvor weiter.


## Aufgabe 3 — Klassendiagramm

| Verstoß | ohne Regeln | mit Regeln |
|---|---|---|
| künstliche Schlüssel | 0 | 0 |
| technische statt fachliche Datentypen | 0 | 0 |
| Erfundenes (Attribute, Klassen, Operationen) | 0 | 0 |
| fehlende oder abweichende Multiplizitäten | 0 | 0 |
| Assoziation statt Komposition | 0 | 0 |

**Was die Regeln behoben haben und was nicht:** Die Regeln haben die fehlenden Datentypen verbessert. Die übrigen Beziehungen waren bereits im ersten Entwurf richtig.

### Meine Regeln für Datenmodelle

- Nur Klassen und Attribute aus der Beschreibung verwenden.
- Keine künstlichen Schlüssel wie `id` ergänzen.
- Fachliche Datentypen verwenden.
- Alle Multiplizitäten korrekt angeben.
- Vererbung und Komposition passend einsetzen.
- Keine Operationen hinzufügen.


## Aufgabe 4 — Zustandsdiagramm


| Abweichung laut Agent | Urteil | Begründung |
|---|---|---|
| Lehrperson nicht ausdrücklich genannt | nicht berechtigt | Die Übergänge sind ausreichend beschriftet. |
| Kein expliziter Endzustand | nicht berechtigt | Die endgültigen Zustände haben keine ausgehenden Übergänge. |
| Zeitbedingung als Guard | nicht berechtigt | Die Bedingung ist passend dargestellt. |

## Ein System, vier Sichten


### Was kommt mehrfach vor?

| Element | Use-Case | Aktivität | Klassen | Zustand |
|---|---|---|---|---|
| Studierende | Akteur | Studentin | Studierende(r) | — |
| Lehrperson | Akteur | Lehrperson benachrichtigen | Lehrende(r) | — |
| Sprechstunde | Sprechstunde anlegen | Sprechstunde auswählen | Sprechstunde | — |
| Zeitfenster | Zeitfenster buchen | Zeitfenster auswählen | Zeitfenster | frei, gebucht, gesperrt |
| Buchung | — | Buchung eintragen | Buchung | — |


### Wo passt es nicht zusammen?

- Im Klassendiagramm heißen die Klassen „Lehrperson“ und „Student“, in meiner Zeichnung „Lehrende“ und „Studierende“.
- In meiner Zustandszeichnung fehlen die Zeitbedingung beim Stornieren und die Absage aus allen drei angebotenen Zuständen.

### Aus „Zeitfenster“ wird „Termin“

**Stellen:** 25 Vorkommen in 5 Dateien