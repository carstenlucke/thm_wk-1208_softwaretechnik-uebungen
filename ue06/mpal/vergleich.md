# Von Hand und mit dem Agenten — Terminplaner für die THM

## Aufgabe 1 — Use-Case-Diagramm

Im Grunde gleich, ich habe mehr include Beziehungen aufgeschrieben, die nicht unbedingt notwendig sind. Zum Beispiel inkludiert das Stornieren oder Absagen ein vorheriges Buchen oder Anlegen. Dies kann man aber auch weg lassen wenn man das ganze aus der Sicht einer Sitzung sieht. Man muss nicht vorher etwas buchen nur um stornieren zu können, wenn man in einer anderen Sitzung storniert als man bucht. 
Ich habe das Herunterladen des Termins allen als Use-Case zugeteilt und habe das Buchen mit einer Include Beziehung verbunden. Selbe Begründung wie vorher erlaubt diese Beziehung weg zu lassen.
Das Extend wurde nicht über Extension Points gelöst sondern als Kommentar zur Warteliste hinzugefügt.
Das Aufteilen in Zeitfenster wurde auch als Kommentar gelöst.
Bei der Benachrichtigung gibt es keine Beziehung zum Akteuren. Hier bin ich mir unsicher gewesen ob man als reiner Empfänger eines Use-Cases auch eine Beziehung zum Use-Case hat.
Der Lehrende kann Sprechstunden anlegen, das war nicht eindeutig definiert.
Ich habe auch die Anmeldung als eine Use-Case an alle gegeben. Ich weiß nicht, ob dies notwendig ist, oder durch das Include schon mit inbegriffen ist.

**Meine Korrektur in `usecase.puml`:**

Den Kommentar beim Extend habe ich entfernt und den Kommentar für das Aufteilen lasse ich da, auch wenn das anders ist als in meiner Version, da dies das ganze übersichtlicher macht.

## Aufgabe 2 — Aktivitätsdiagramm

Nix verbessert oder geändert. Der Agent hat alles richtig gemacht.

**Die Änderung um die Warteliste:** 

Der Agent hat nur das gemacht was er machen sollte. Alles richtig eingefügt.

## Aufgabe 3 — Klassendiagramm

| Verstoß | ohne Regeln | mit Regeln |
|---|---|---|
| künstliche Schlüssel | kein Verstoß | kein Verstoß |
| technische statt fachlicher Datentypen | kein Verstoß | kein Verstoß |
| Erfundenes (Attribute, Klassen, Operationen) | kein Verstoß | kein Verstoß |
| fehlende oder abweichende Multiplizitäten | kein Verstoß | kein Verstoß |
| Assoziation statt Komposition | eine fehlt, eine ist da | kein Verstoß |

**Was die Regeln behoben haben und was nicht:**

Er hat schon ohne die Regeln alles richig gemacht. Ich habe jetzt keine neue Regel hinzugefügt sondern eher nur gesagt die Buchung soll als eine Aggregation behandelt werden. Damit ich einfach die Regeln ausprobieren kann, aber an sich brauchte ich keine.

Er hat aber meinen Versuch die Multiplizität zu manipulieren ignoriert und hat sich eher an die Beschreibung gehalten. Die Assoziation hat er abgeändert.

### Meine Regeln für Datenmodelle

Eine Buchung gehört zum Zeitfenster als Aggregation. Das Zeitfenster hat nur eine Buchung.

## Aufgabe 4 — Zustandsdiagramm

| Abweichung laut Agent | Urteil | Begründung |
|---|---|---|
| Bedinung soll als Event gekennzeichnet werden | Begrüdnet aber nicht für uns | Es stimmt, es ist eine Art Event welches dann dazu führt. Aber wir sollten ja die Bedinung in den Klammern eintragen. |
Gab nur 3 Abweichungen und alle drei beziehen sich auf die Eckige Klammer.

## Ein System, vier Sichten

### Was kommt mehrfach vor?

| Element | Use-Case | Aktivität | Klassen | Zustand |
|---|---|---|---|---|
| Personen | Akteur | SwimmingLane | Klasse |  |
| Zeitfenster | Teil der UseCases | Interaktion in Aktivitäten | Klasse | Zustand handelt drum |
| Handlungen | Uses | Aktivitäten | Methoden in den Klassen | Zustandsübergänge |

### Wo passt es nicht zusammen?

Die Endzustände sind immer etwas anders. Bei dem Zustandsdiagramm endet es mit offen stehenden Zeitfenstern. Bei der Sprechstunde geht es gar nicht so weit, da wir nur die Buchung uns anschauen. Use-Case und Klassendiagramm stellen diese gar nicht dar.

An sich sind die ehere Ergänzend zueinander als austauschbar. 

### Aus „Zeitfenster“ wird „Termin“

**Stellen:** 6 in 4 Dateien
