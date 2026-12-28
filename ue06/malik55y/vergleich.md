# Von Hand und mit dem Agenten — Terminplaner für die THM

<!-- Aufgaben 1 bis 4 des Übungsblatts und „Vor der nächsten Vorlesung“.
     Ersetzen Sie jedes „…“ durch Ihre Angabe und fügen Sie so viele
     Zeilen hinzu, wie Sie benötigen. Löschen Sie die Kommentare, sobald
     Sie fertig sind. -->

## Aufgabe 1 — Use-Case-Diagramm


- Keine Änderungen nötig gewesen

**Meine Korrektur in `usecase.puml`:** …

<!-- Schritt 6: was Sie selbst im Text geändert haben und warum. -->

## Aufgabe 2 — Aktivitätsdiagramm

<!-- Schritt 4: Was stimmte am Diagramm des Agenten nicht, und was haben
     Sie verbessert? -->

- Mein bester Freund hat diesmla alles richtig glaub ich 

**Die Änderung um die Warteliste:** …

<!-- Schritt 7: Hat der Agent nur ergänzt, was verlangt war? Ist die neue
     Verzweigung richtig eingefügt? -->

## Aufgabe 3 — Klassendiagramm

<!-- Schritte 4 und 7: Zahl der Verstöße je Art, ohne und mit Ihren
     Regeln. -->

| Verstoß | ohne Regeln | mit Regeln |
|---|---|---|
| künstliche Schlüssel | Nein| Nein |
| technische statt fachlicher Datentypen | Nein | Nein |
| Erfundenes (Attribute, Klassen, Operationen) | Nein |  nein|
| fehlende oder abweichende Multiplizitäten | Ja | Ja |
| Assoziation statt Komposition | Ja | Ja |

**Was die Regeln behoben haben und was nicht:** Ich hab co pilot dreimla gesagt das nichts verändert wurde er meinte hast recht hier nun ist es richtig 3 mal ich vertsehe nicht wieso,denke weil er halluziniert.

### Meine Regeln für Datenmodelle

<!-- Schritt 5: knapp und eindeutig, als Liste. Der Agent liest diesen
     Abschnitt in Schritt 6. -->

- Erfinde keine Künstliche schlüssel wie id,erfinde keine opaeranden attribute oder klassen die keine beschreibung haben ,Multiplizitäten, die fehlen oder vom Text abweichen,eine einfache Assoziation, wo die Beschreibung ein Ganzes und seine Teile nennt, die mit ihm gelöscht werden.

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

- **Warteliste ohne Datenort.** `Auf Warteliste setzen` (Use-Case, erweitert `Zeitfenster buchen`) und die Aktion „Setzt die Studentin auf die Warteliste“ (Aktivität) haben im Klassendiagramm keine Entsprechung: Es gibt weder eine Klasse `Warteliste` noch eine Beziehung zwischen `Studierende` und `Sprechstunde`, an der ein Wartelistenplatz hängt.
- **Sperren fehlt als Use-Case.** Das Zustandsdiagramm kennt `gesperrt` mit `sperren` und `freigeben`; im Use-Case-Diagramm gibt es dafür keinen Use-Case der Lehrenden. Im Klassendiagramm hat `Zeitfenster` außerdem kein Attribut, das diesen Zustand aufnimmt.
- **Zustände ohne Ort im Klassendiagramm.** `Zeitfenster` ist dort eine leere Klasse; `frei`, `gebucht`, `gesperrt`, `abgesagt`, `wahrgenommen` und `verfallen` kommen nicht vor. `gebucht` lässt sich höchstens aus der 0..1-Buchung ableiten, die übrigen gar nicht. Besonders `abgesagt` betrifft laut Zustandsdiagramm das ganze Zeitfenster, im Klassendiagramm gibt es aber auch an `Sprechstunde` keinen Status.
- **Löschen oder abgesagt?** Die Komposition `Sprechstunde *-- Zeitfenster` sagt, ein Zeitfenster wird mit seiner Sprechstunde gelöscht. Das Zustandsdiagramm führt abgesagte Zeitfenster dagegen in einen Endzustand `abgesagt`, in dem sie weiter existieren. Das Klassendiagramm kennt nur den ersten Weg; für den zweiten fehlt ein Status.
- **iCal: herunterladen oder geschickt bekommen?** Im Use-Case-Diagramm ist `iCal-Datei herunterladen` ein eigener, von Studierenden ausgelöster Use-Case; in der Aktivität schickt der Terminplaner die iCal-Datei automatisch als Teil der Buchungsbestätigung. Außerdem bindet `Zeitfenster buchen` den iCal-Use-Case nicht per «include» ein.
- **Benachrichtigung beim Buchen fehlt im Use-Case.** Die Aktivität benachrichtigt im Buchungsablauf die Lehrperson; im Use-Case-Diagramm ist `Benachrichtigen` nur von `Sprechstunde absagen` und `Buchung stornieren` eingebunden, nicht von `Zeitfenster buchen`.
- **Anmeldung: prüfen oder nur behaupten?** Der Use-Case `Mit Hochschulkonto anmelden` hat den `Anmeldedienst` als Akteur, der die Anmeldung prüft. Die Aktivität enthält nur die Aktion der Studentin „Meldet sich mit dem Hochschulkonto an“, aber keine Prüfung durch den Anmeldedienst und keine Verzweigung „Anmeldung gültig?“.
- **Sekretariat ohne Konto.** Im Use-Case-Diagramm legt das Sekretariat Sprechstunden an und muss dafür laut «include» angemeldet sein. Im Klassendiagramm ist `Sekretariat` keine `Person` und hat kein `Hochschulkonto`; damit fehlt die Datengrundlage für diese Anmeldung.
- **15-Minuten-Zeitfenster ohne eigene Zeitangabe.** Der Use-Case nennt die Unterteilung in 15-Minuten-Fenster; im Zustandsdiagramm fehlt am Übergang `gebucht --> frei : stornieren` die Bedingung „nur bis zwei Stunden vor Beginn“, und `wahrgenommen` sowie `verfallen` hängen an `Beginn erreicht`. Im Klassendiagramm hat `Zeitfenster` weder Beginn noch Ende; nur `Sprechstunde` trägt `beginn` und `ende`. Damit fehlt die Zeitangabe, an der die Frist und der Zustandswechsel festgemacht werden.
- **Namen laufen auseinander.** `Lehrende(r)` (Use-Case) heißt im Klassendiagramm `Lehrperson`; `Studierende(r)` heißt dort `Studierende` und in der Aktivität `Studentin`; der Use-Case `Zeitfenster buchen` heißt in der Aktivität `Ein Zeitfenster buchen`. Gemeint ist jeweils dasselbe, aber ein Modellwerkzeug würde daraus verschiedene Elemente machen.

### Aus „Zeitfenster“ wird „Termin“

**Stellen:** … in … Dateien
