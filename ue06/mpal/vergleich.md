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

<!-- Schritt 4: Was stimmte am Diagramm des Agenten nicht, und was haben
     Sie verbessert? -->

- …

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
