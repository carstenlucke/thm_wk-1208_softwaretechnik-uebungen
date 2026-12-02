# Von Hand und mit dem Agenten — Terminplaner für die THM

<!-- Aufgaben 1 bis 4 des Übungsblatts und „Vor der nächsten Vorlesung“.
     Ersetzen Sie jedes „…“ durch Ihre Angabe und fügen Sie so viele
     Zeilen hinzu, wie Sie benötigen. Löschen Sie die Kommentare, sobald
     Sie fertig sind. -->

## Aufgabe 1 — Use-Case-Diagramm

<!-- Schritt 5: Was hat der Agent anders gemacht als Sie? Achten Sie auf
     Erfundenes und Fehlendes, Use-Case oder Schritt, «include» und
     «extend», den Anmeldedienst. -->

- Beim Agenten fehlt „Benachrichtigen“ komplett. Steht aber zweimal in der Beschreibung (beim Absagen und beim Stornieren).
- Der Agent hat nur ein «extend» (Warteliste). Ich dachte erst, da müssten mehr sein, weil einiges optional ist. Aber «extend» heißt nur: passiert während eines anderen Use-Cases unter einer Bedingung. Das ist nur bei der Warteliste so, der Agent hat hier also recht.
- Fand komisch, dass man stornieren kann, ohne gebucht zu haben. Ist aber eine Vorbedingung und kommt nicht ins Diagramm, weil Use-Case-Diagramme keine Reihenfolge zeigen.
- Anmelden hab ich komplett anders gemacht. Der Agent hat es als Use-Case mit «include» an vier Stellen. Laut Übungsblatt ist es eher eine Vorbedingung, der Anmeldedienst aber ein Akteur.

**Meine Korrektur in `usecase.puml`:** „Benachrichtigen“ als Use-Case ergänzt, mit «include» von „Sprechstunde absagen“ und „Buchung stornieren“. Hat komplett gefehlt, obwohl’s zweimal in der Beschreibung steht.

<!-- Schritt 6: was Sie selbst im Text geändert haben und warum. -->

## Aufgabe 2 — Aktivitätsdiagramm

<!-- Schritt 4: Was stimmte am Diagramm des Agenten nicht, und was haben
     Sie verbessert? -->

- Zusammenführungen nach den Rauten waren beim Agenten ok, die Gabelung für „zugleich“ auch.
- Rückweg war falsch: Der Agent hat zweimal dasselbe geprüft („frei?“ und „vergeben?“) und statt zurückzuspringen eine doppelte Aktion „erneut anzeigen“ erfunden. Hab ich selbst korrigiert, jetzt geht [nein] zurück zu „Freie Zeitfenster anzeigen“.
- „Buchung abgeschlossen“ war als eigene Aktion drin, ist aber eigentlich nur das Ende. Hab ich rausgenommen.
- Verzweigungen waren als Sechseck mit der Frage drin gezeichnet statt als Raute mit [ja]/[nein] an den Pfeilen, und bei „angemeldet?“ fehlte [ja] ganz. Hab ich angepasst.

**Die Änderung um die Warteliste:** Laut git diff hat der Agent nur Zeilen hinzugefügt und nichts anderes geändert, passt also. Der Warteliste-Weg endet richtig in einem Endknoten. Bei „Warteliste annehmen?“ fehlt aber die Beschriftung [nein], und die neue Raute heißt genauso wie die spätere Prüfung („Zeitfenster frei?“), obwohl was anderes gemeint ist. Ist etwas verwirrend.

<!-- Schritt 7: Hat der Agent nur ergänzt, was verlangt war? Ist die neue
     Verzweigung richtig eingefügt? -->

## Aufgabe 3 — Klassendiagramm

<!-- Schritte 4 und 7: Zahl der Verstöße je Art, ohne und mit Ihren
     Regeln. -->

| Verstoß | ohne Regeln | mit Regeln |
|---|---|---|
| künstliche Schlüssel | 0 | 0 |
| technische statt fachlicher Datentypen | 0 | 0 |
| Erfundenes (Attribute, Klassen, Operationen) | 2 | 0 |
| fehlende oder abweichende Multiplizitäten | 0 | 0 |
| Assoziation statt Komposition | 0 | 0 |

**Was die Regeln behoben haben und was nicht:** Der Agent war schon ohne Regeln ziemlich gut. Einziges Problem: + vor allen Attributen und <<abstract>> bei Person, beides steht nicht im Text und ist eher Programmierung. Mit den Regeln war beides weg, sonst hat sich nichts geändert. Er hat alle Regeln befolgt. Was beide Male gleich ist: Das Hochschulkonto ist keine eigene Klasse, Kennung und Name stehen direkt bei Person.

### Meine Regeln für Datenmodelle

<!-- Schritt 5: knapp und eindeutig, als Liste. Der Agent liest diesen
     Abschnitt in Schritt 6. -->

- Verwende fachliche Datentypen wie Kennung, Uhrzeit oder Raum, keine technischen wie string, int, date oder SQL-Typen.
- Nimm nur Dinge auf, die im Text stehen, auch wenn sie eine gute Ergänzung wären. Keine Operationen.
- Verwende keine künstlichen Schlüssel wie id.
- Jede Assoziation bekommt an beiden Enden die richtige Multiplizität aus dem Text.
- Wenn Teile mit dem Ganzen gelöscht werden, verwende eine Komposition statt einer einfachen Assoziation.
- Schreibe keine Programmier-Details: keine Sichtbarkeiten wie + oder -, kein <<abstract>>, wenn es nicht im Text steht.

## Aufgabe 4 — Zustandsdiagramm

<!-- Schritt 5: jede Abweichung, welche der Agent gemeldet hat, mit Ihrem
     Urteil (berechtigt / nicht berechtigt) und einem Satz Begründung. -->

| Abweichung laut Agent | Urteil | Begründung |
|---|---|---|
| Zustand gesperrt fehlt | berechtigt | Steht drin: Lehrende können sperren und freigeben. |
| Zustand abgesagt fehlt | berechtigt | Steht drin: „das Zeitfenster ist dann abgesagt“. |
| Zustand wahrgenommen fehlt | berechtigt | Steht drin, gebuchtes Zeitfenster bei Beginn. |
| Zustand verfallen fehlt | berechtigt | Steht drin, freies oder gesperrtes bei Beginn. |
| frei → gesperrt : sperren fehlt | berechtigt | Steht so im Text. |
| gesperrt → frei : freigeben fehlt | berechtigt | Steht so im Text. |
| frei → abgesagt fehlt | berechtigt | Absagen geht aus frei, gebucht und gesperrt. Hab ich mit Oberzustand „angeboten“ gelöst, ein Pfeil statt drei. |
| gebucht → abgesagt fehlt | berechtigt | Wie oben, über „angeboten“ gelöst. |
| gesperrt → abgesagt fehlt | berechtigt | Wie oben, über „angeboten“ gelöst. |
| gebucht → wahrgenommen fehlt | berechtigt | Steht so im Text. |
| frei → verfallen fehlt | berechtigt | Steht so im Text. |
| gesperrt → verfallen fehlt | berechtigt | Steht so im Text. |
| Lehrende als Ausgangszustand falsch | berechtigt | Lehrende sind die Person, die absagt, kein Zustand vom Zeitfenster. |
| Lehrende ist kein gültiger Zustand | berechtigt | Gleicher Fehler wie oben, hab Personen und Zustände verwechselt. |
| absagen führt zu Frei statt abgesagt | berechtigt | Laut Text ist es danach abgesagt, nicht frei. |
| stornieren ohne Bedingung | berechtigt | Geht nur bis zwei Stunden vor Beginn, also [bis 2 Std. vor Beginn] ergänzt. |
| Endzustand fehlt | berechtigt | Abgesagt, wahrgenommen, verfallen ändern sich nicht mehr, also Pfeil zu [*]. |

### Ein System, vier Sichten

### Was kommt mehrfach vor?

| Element | Use-Case | Aktivität | Klassen | Zustand |
|---|---|---|---|---|
| Zeitfenster | im Use-Case „Zeitfenster buchen“ | in Aktionen wie „Freies Zeitfenster auswählen“ | Klasse Zeitfenster | das ganze Diagramm sind die Zustände eines Zeitfensters |
| Lehrperson | Akteur „Lehrende“ | nur in der Aktion „Lehrperson benachrichtigen“ | Klasse Lehrperson | — |
| Studierende | Akteur „Studierende“ | Bahn „Studentin“ | Klasse Studierende | — |
| Sprechstunde | Use-Cases „Sprechstunde anlegen/absagen“ | Aktion „Sprechstunde auswählen“ | Klasse Sprechstunde | Ereignis „Sprechstunde absagen“ |
| Buchung | Use-Cases „Zeitfenster buchen“, „Buchung stornieren“ | Aktion „Buchung eintragen“ | Klasse Buchung | Zustand „gebucht“ |
| Anmeldung | Use-Case „Mit Hochschulkonto anmelden“, Akteur Anmeldedienst | Aktion „Mit Hochschulkonto anmelden“ | — (nur Kennung bei Person) | — |
| Warteliste | Use-Case „Auf Warteliste setzen lassen“ | Aktion „Studentin auf die Warteliste setzen“ | — | — |

### Wo passt es nicht zusammen?

- Gleiche Sachen heißen überall anders: Lehrende vs. Lehrperson, Studierende vs. Studentin.
- Die Warteliste gibt es im Use-Case- und Aktivitätsdiagramm, aber im Klassendiagramm nicht. Wo wird die dann gespeichert?
- Das Zeitfenster hat im Zustandsdiagramm Zustände (frei, gebucht, gesperrt …), aber im Klassendiagramm kein Attribut dafür.
- Sperren und Freigeben gibt’s im Zustandsdiagramm, aber keinen Use-Case dafür.
- Das Hochschulkonto ist im Use-Case-Diagramm wichtig, im Klassendiagramm aber keine eigene Klasse.

### Aus „Zeitfenster“ wird „Termin“

**Stellen:** 15 in 4 Dateien

Im Zustandsdiagramm steht das Wort gar nicht, obwohl’s komplett ums Zeitfenster geht. Würde man beim Umbenennen leicht vergessen.