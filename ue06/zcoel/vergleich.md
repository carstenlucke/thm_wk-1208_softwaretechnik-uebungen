# Von Hand und mit dem Agenten — Terminplaner für die THM

<!-- Aufgaben 1 bis 4 des Übungsblatts und „Vor der nächsten Vorlesung“.
     Ersetzen Sie jedes „…“ durch Ihre Angabe und fügen Sie so viele
     Zeilen hinzu, wie Sie benötigen. Löschen Sie die Kommentare, sobald
     Sie fertig sind. -->

## Aufgabe 1 — Use-Case-Diagramm

<!-- Schritt 5: Was hat der Agent anders gemacht als Sie? Achten Sie auf
     Erfundenes und Fehlendes, Use-Case oder Schritt, «include» und
     «extend», den Anmeldedienst. -->

- Auf den ersten Blick sieht das Diagramm vom Agenten echt ordentlicher aus als meins, aber wenn man genauer hinschaut, hat er sich einen Use Case ausgedacht, nämlich „Mit Hochschulkonto anmelden“. Das ist aber eigentlich kein Use Case, sondern nur ein Schritt, den man vorm Buchen, Anlegen usw. machen muss. Dadurch zeigen bei ihm auch alle «include»-Pfeile auf Anmelden. Bei mir zeigen die auf „Betroffene benachrichtigen“, so wie es auch in der Beschreibung steht. Der Agent hat Benachrichtigen nur als Notiz drin.
- Das «extend» bei der Warteliste haben wir beide gleich und auch richtig gemacht. Er schreibt die Bedingung aber nur an den Pfeil, ich habe sie als Erweiterungspunkt direkt in „buchen“ geschrieben.
- Ehrlich gesagt hab ich auch ein paar Sachen vergessen. Bei mir fehlt der Name vom System am Kasten und mein Anmeldedienst ist mit nichts verbunden. Seine Notizen mit dem 15-Minuten-Zeitfenster usw. hatte ich nicht, das sind aber so Zusatzinfos, die man in einem Use-Case-Diagramm nicht unbedingt braucht.

<!-- Schritt 6: was Sie selbst im Text geändert haben und warum. -->

**Meine Korrektur in `usecase.puml`:** Ich habe den Use Case „Mit Hochschulkonto anmelden“ gelöscht und den Anmeldedienst direkt mit den Use Cases verbunden, für die man sich anmelden muss, weil Anmelden kein eigener Use Case ist.



## Aufgabe 2 — Aktivitätsdiagramm

<!-- Schritt 4: Was stimmte am Diagramm des Agenten nicht, und was haben
     Sie verbessert? -->

- Fork und Join haben wir beide gleich. Der Agent hat aber die zwei Bahnen „Studentin“ und „Terminplaner“, die hatte ich nicht.
- Beim Anmelden hab ich mich an den Folien orientiert und einen Weg „nicht anmelden“ gemacht, der zum Ende führt. Das steht aber gar nicht in der Beschreibung, da meldet sie sich einfach an und es geht weiter. Der Agent hat das richtig mit Verzweigung und Zusammenführung gelöst.
- „Anliegen eintragen“ hatte ich gar nicht als Aktion.
- Bei „vergeben“ geht es beim Agenten richtig zurück zu „Freie Zeitfenster anzeigen“. Mein „Buchung beenden“ und „weiteres Vorgehen“ sind erfunden.
- Am Diagramm vom Agenten musste ich kaum was verbessern. „Buchung abgeschlossen“ als eigene Aktion bräuchte es eigentlich nicht, das ist ja einfach das Ende.

**Die Änderung um die Warteliste:** …

Der Agent hat nur ergänzt und sonst nichts geändert, im git diff gibt es keine gelöschten Zeilen. Die neue Verzweigung kommt richtig direkt nach „Freie Zeitfenster anzeigen“ und der Weg über die Warteliste endet mit einem Endknoten. Was passiert, wenn sie die Warteliste ablehnt, stand nicht im Auftrag, da hat der Agent den Ablauf einfach auch enden lassen.

## Aufgabe 3 — Klassendiagramm

| Verstoß | ohne Regeln | mit Regeln |
|---|---|---|
| künstliche Schlüssel | 0 | 0 |
| technische statt fachlicher Datentypen | 12 | 0 |
| Erfundenes (Attribute, Klassen, Operationen) | 0 | 0 |
| fehlende oder abweichende Multiplizitäten | 1 | 0 |
| Assoziation statt Komposition | 0 | 0 |

**Was die Regeln behoben haben und was nicht:** Die Regeln haben alle Verstöße behoben, vor allem die technischen Datentypen wie String und Date, die jetzt fachlich sind, und die falsche Multiplizität beim Sekretariat. Was geblieben ist, sind die „+“ vor den Attributen, die braucht man im Datenmodell eigentlich nicht, aber dazu hatte ich keine Regel geschrieben.

### Meine Regeln für Datenmodelle

- Verwende keine künstlichen Schlüssel wie id, nur Attribute, die in der Beschreibung stehen.
- Verwende fachliche Datentypen statt technischer, also zum Beispiel Kennung, Name, Titel, Studiengang, Raum, Datum, Uhrzeit, Zeitpunkt oder Text statt String, int, Date oder Time.
- Erfinde keine Klassen, Attribute oder Operationen, die nicht in der Beschreibung stehen, und schreib keine Operationen ins Datenmodell.
- Schreib an beide Enden jeder Assoziation eine Multiplizität, genau nach dem Text: „genau eine“ = 1, „höchstens eine“ = 0..1, „mindestens eine“ und „mehrere“ = 1..*, „beliebig viele“ = 0..*.
- Wenn Teile mit dem Ganzen gelöscht werden, benutze eine Komposition.

## Aufgabe 4 — Zustandsdiagramm

<!-- Schritt 5: jede Abweichung, welche der Agent gemeldet hat, mit Ihrem
     Urteil (berechtigt / nicht berechtigt) und einem Satz Begründung. -->

| Abweichung laut Agent | Urteil | Begründung |
|---|---|---|
| Übergang gesperrt → verfallen fehlt | berechtigt | In der Beschreibung steht, dass auch ein gesperrtes Zeitfenster verfällt, den Pfeil hatte ich vergessen. |
| frei → verfallen ohne Auslöser | berechtigt | Das Ereignis „Beginn erreicht“ fehlte am Pfeil. |
| gebucht → wahrgenommen ohne Auslöser | berechtigt | Auch hier fehlte „Beginn erreicht“. |
| Keine Endknoten | berechtigt | Abgesagt, wahrgenommen und verfallen ändern sich nicht mehr, also gehören sie an einen Endknoten. |
| „anlegen“ am Pfeil vom Startknoten | berechtigt | Der Pfeil vom Startknoten darf in UML keinen Auslöser haben. |
## Ein System, vier Sichten

<!-- Vor der nächsten Vorlesung. -->

### Was kommt mehrfach vor?

| Element | Use-Case | Aktivität | Klassen | Zustand |
|---|---|---|---|---|
| Zeitfenster | im Use-Case „Zeitfenster buchen“ | in Aktionen „Freie Zeitfenster anzeigen“, „Zeitfenster auswählen“ | Klasse „Zeitfenster“ | das ganze Diagramm, aber das Wort selbst kommt nicht vor |
| Lehrperson | Akteur „Lehrende“ | in Aktion „Lehrperson benachrichtigen“ | Klasse „Lehrperson“ | — |
| Studierende | Akteur „Studierende“ | Bahn „Studentin“ | Klasse „Studierende“ | — |
| Sprechstunde | Use-Cases „Sprechstunde anlegen“ und „absagen“ | Aktion „Sprechstunde auswählen“ | Klasse „Sprechstunde“ | Übergang „absagen“ |
| Buchung | Use-Case „Buchung stornieren“ | Aktion „Buchung eintragen“ | Klasse „Buchung“ | Zustand „gebucht“, Übergänge „buchen“ und „stornieren“ |
| Warteliste | Use-Case „Auf Warteliste setzen lassen“ | Aktion „Studentin auf die Warteliste setzen“ | — | — |
| Terminplaner | Systemgrenze | Bahn „Terminplaner“ | — | — |

### Wo passt es nicht zusammen?

- Die Namen sind nicht einheitlich: im Use-Case „Lehrende“, sonst „Lehrperson“, und im Aktivitätsdiagramm „Studentin“ statt „Studierende“.
- Die Warteliste gibt es im Use-Case und im Aktivitätsdiagramm, aber im Klassendiagramm gibt es keinen Ort, wo sie gespeichert wird.
- Die Zustände frei, gebucht, gesperrt usw. haben im Klassendiagramm keinen Platz, die Klasse Zeitfenster hat gar keine Attribute.
- Sperren und Freigeben gibt es im Zustandsdiagramm, aber im Use-Case-Diagramm gibt es dafür keinen Use-Case.

### Aus „Zeitfenster“ wird „Termin“

**Stellen:** 14 in 3 Dateien. Im Zustandsdiagramm kommt das Wort gar nicht vor, obwohl es da nur um das Zeitfenster geht. Das sieht man also beim Umbenennen leicht nicht.