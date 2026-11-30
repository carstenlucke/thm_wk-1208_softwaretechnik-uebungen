# Von Hand und mit dem Agenten — Terminplaner für die THM

<!-- Aufgaben 1 bis 4 des Übungsblatts und „Vor der nächsten Vorlesung“.
     Ersetzen Sie jedes „…“ durch Ihre Angabe und fügen Sie so viele
     Zeilen hinzu, wie Sie benötigen. Löschen Sie die Kommentare, sobald
     Sie fertig sind. -->

## Aufgabe 1 — Use-Case-Diagramm

<!-- Schritt 5: Was hat der Agent anders gemacht als Sie? Achten Sie auf
     Erfundenes und Fehlendes, Use-Case oder Schritt, «include» und
     «extend», den Anmeldedienst. -->

-- Der Agent hat „15-Minuten-Zeitfenster erzeugen“ als eigenen Use-Case mit «include» dargestellt. Ich hatte die Einteilung als Teil von „Sprechstunde anlegen“ verstanden und deshalb kein eigenes Oval gezeichnet.
- Bei der Anmeldung habe ich eine Vorbedingung verwendet, weil in der Beschreibung steht, dass man sich vorher anmelden muss. Der Agent hat stattdessen vier «include»-Beziehungen eingezeichnet.
- Ich habe „Anmeldung prüfen“ als eigenen Use-Case dargestellt und mit dem Anmeldedienst des Rechenzentrums verbunden. Der Agent hat den Anmeldedienst direkt mit „Mit Hochschulkonto anmelden“ verbunden.
- Beide Diagramme enthalten die Warteliste als «extend». Bei mir steht der Erweiterungspunkt im Use-Case „Zeitfenster buchen“. Beim Agenten steht nur die Bedingung „Sprechstunde ausgebucht“ an der Beziehung.
- Der Agent hat die Benachrichtigungen zusätzlich mit den betroffenen Akteuren verbunden. Bei mir sind sie nur über «include» mit dem Absagen bzw. Stornieren verbunden.

**Meine Korrektur in `usecase.puml`:** 


<!-- Schritt 6: was Sie selbst im Text geändert haben und warum. -->
Ich habe beim Use-Case „Zeitfenster buchen“ den Erweiterungspunkt „Verfügbarkeit prüfen“ ergänzt. Der Agent hatte nur die «extend»-Beziehung mit der Bedingung „Sprechstunde ausgebucht“ angegeben. Der Erweiterungspunkt beschreibt, an welcher Stelle die Warteliste angeboten werden kann. Die Bedingung legt fest, wann das passiert.

## Aufgabe 2 — Aktivitätsdiagramm

<!-- Schritt 4: Was stimmte am Diagramm des Agenten nicht, und was haben
     Sie verbessert? -->

- - In meiner Handzeichnung habe ich „Freie Zeitfenster ansehen“ zusätzlich eingezeichnet. Beim Agenten gibt es nur „Freie Zeitfenster anzeigen“.
- Ich habe „Zeitfenster erneut auswählen“ als eigene Aktion dargestellt. Der Agent führt stattdessen direkt zur Anzeige der freien Zeitfenster zurück.
- Die drei Aktionen am Ende sind in beiden Diagrammen parallel dargestellt.
- Ich habe beim Agentendiagramm keine Fehler gefunden und deshalb nichts geändert.

**Die Änderung um die Warteliste:** 
Der Agent hat die Warteliste an der richtigen Stelle ergänzt. Wenn beim Anzeigen kein freies Zeitfenster vorhanden ist, wird der Studentin die Warteliste angeboten. Nimmt sie das Angebot an, wird sie auf die Warteliste gesetzt. Lehnt sie ab, endet der Ablauf ebenfalls. Mit `git diff` habe ich überprüft, dass der Agent nur den neuen Wartelisten-Zweig ergänzt und nichts vom bisherigen Ablauf entfernt hat.

<!-- Schritt 7: Hat der Agent nur ergänzt, was verlangt war? Ist die neue
     Verzweigung richtig eingefügt? -->

## Aufgabe 3 — Klassendiagramm

<!-- Schritte 4 und 7: Zahl der Verstöße je Art, ohne und mit Ihren
     Regeln. -->

| Verstoß | ohne Regeln | mit Regeln |
|---|---|---|
| künstliche Schlüssel | 0 | 0 |
| technische statt fachlicher Datentypen | 9 | 0 |
| Erfundenes (Attribute, Klassen, Operationen) | 0 | 0 |
| fehlende oder abweichende Multiplizitäten | 0 | 0 |
| Assoziation statt Komposition | 0 | 0 |

**Was die Regeln behoben haben und was nicht:** 

Durch meine Regeln hat der Agent die technischen Datentypen durch fachliche Datentypen ersetzt. Die Anzahl dieser Verstöße ist dadurch von 9 auf 0 gesunken. Bei den anderen geprüften Verstoßarten gab es keine Veränderung. Die Regeln haben also vor allem bei den Datentypen geholfen.

### Meine Regeln für Datenmodelle

<!-- Schritt 5: knapp und eindeutig, als Liste. Der Agent liest diesen
     Abschnitt in Schritt 6. -->

- - Verwende nur Klassen und Attribute, die in der Beschreibung stehen.
- Verwende fachliche Datentypen wie Kennung, Uhrzeit oder Raum statt technischer Datentypen wie String oder int.
- Füge keine künstlichen Schlüssel wie id hinzu, wenn sie nicht beschrieben sind.
- Übernimm alle Multiplizitäten genau aus der Beschreibung und trage sie an beiden Enden ein.
- Verwende eine Komposition, wenn Teile mit dem Ganzen gelöscht werden.
- Verwende Generalisierung, wenn Klassen gemeinsame Eigenschaften haben.
- Stelle nur das Datenmodell dar und füge keine Operationen hinzu.

## Aufgabe 4 — Zustandsdiagramm

<!-- Schritt 5: jede Abweichung, welche der Agent gemeldet hat, mit Ihrem
     Urteil (berechtigt / nicht berechtigt) und einem Satz Begründung. -->

| Abweichung laut Agent | Urteil | Begründung |
|---|---|---|
| Öffnende Klammer `{` in eigener Zeile | berechtigt | Laut OpenCode muss `state Angeboten {` zusammen in einer Zeile stehen. Die Schreibweise wurde entsprechend angepasst. |

## Ein System, vier Sichten

<!-- Vor der nächsten Vorlesung. -->

### Was kommt mehrfach vor?

| Element | Use-Case | Aktivität | Klassen | Zustand |
|---|---|---|---|---|
| Buchung | Zeitfenster buchen | Buchung eintragen | Buchung | Gebucht |
| Zeitfenster | Zeitfenster buchen | Freie Zeitfenster anzeigen | Zeitfenster | Frei, Gebucht, Gesperrt |
| Sprechstunde | Sprechstunden anlegen | Sprechstunde auswählen | Sprechstunde | Angeboten, Abgesagt |
| Anmeldung | Mit Hochschulkonto anmelden | Mit Hochschulkonto anmelden | – | – |
| Stornierung | Buchung stornieren | – | Buchung | Gebucht → Frei |
| Absage | Sprechstunde absagen | – | Sprechstunde | Abgesagt |


<!-- Je Zelle: unter welchem Namen und in welcher Form das Element dort
     vorkommt (Akteur, Use-Case, Aktion, Klasse, Zustand …), oder „—“. -->

### Wo passt es nicht zusammen?

- Im Use-Case-Diagramm gibt es eine Warteliste, aber im Klassen- und Zustandsdiagramm wird sie nicht dargestellt.
- Im Aktivitätsdiagramm wird die Lehrperson bei einer Buchung benachrichtigt. Im Use-Case-Diagramm ist eine Benachrichtigung der Lehrperson dagegen bei einer Stornierung vorgesehen.
- Im Klassendiagramm gibt es eine Klasse Buchung. Im Zustandsdiagramm wird stattdessen der Zustand Gebucht eines Zeitfensters gezeigt. Das ist kein Widerspruch, sondern eine andere Sicht.


### Aus „Zeitfenster“ wird „Termin“


**Stellen:** Der Begriff „Zeitfenster“ kommt in `usecase.puml`, `aktivitaet.puml`, `klassen.md` und `klassen-regeln.md` vor. In `zustand.md` wird er nicht ausdrücklich verwendet.

**Auswirkung:** Wenn „Zeitfenster“ überall in „Termin“ umbenannt wird, müssen die Bezeichnungen in diesen Dateien angepasst werden. Dabei muss darauf geachtet werden, dass überall dasselbe gemeint ist und keine unterschiedlichen Begriffe für dieselbe Sache verwendet werden.

Bei einer Umbenennung von „Zeitfenster“ in „Termin“ müssten insgesamt 12 Stellen in 3 Dateien angepasst werden: 7 in `aktivitaet.puml`, 3 in `klassen.md` und 2 in `usecase.puml`. In `zustand.md` kommt der Begriff nicht vor.