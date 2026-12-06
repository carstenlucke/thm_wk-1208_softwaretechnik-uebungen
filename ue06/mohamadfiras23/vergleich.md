# Von Hand und mit dem Agenten — Terminplaner für die THM

<!-- Aufgaben 1 bis 4 des Übungsblatts und „Vor der nächsten Vorlesung“.
     Ersetzen Sie jedes „…“ durch Ihre Angabe und fügen Sie so viele
     Zeilen hinzu, wie Sie benötigen. Löschen Sie die Kommentare, sobald
     Sie fertig sind. -->

## Aufgabe 1 — Use-Case-Diagramm

- **Inhalte:** `ki-referenz-usecase.puml` und `usecase.puml` enthalten die in Beschreibung 1 genannten Funktionen, Rollen, Angaben zur Sprechstunde und die Beschränkung der Sekretariate auf betreute Lehrende. Es fehlen keine wesentlichen fachlichen Inhalte; zusätzliche Funktionen aus den anderen Beschreibungen werden nicht erfunden.
- **Use-Cases oder Schritte:** Buchen, Stornieren, Anlegen, Absagen und iCal-Download sind Nutzerziele. Aufteilen, Prüfen und Benachrichtigen sind dagegen verpflichtende Teilschritte; beide Diagramme lagern sie als inkludierte Use-Cases aus. Das ist eine mögliche Detailmodellierung, macht sie aber nicht zu eigenständigen Nutzerzielen.
- **Include und Anmeldung:** Die Include-Pfeile zeigen in beiden Diagrammen richtig vom aufrufenden zum eingebundenen Use-Case. Die Referenz bindet zusätzlich die Anmeldung bei allen vier geschützten Vorgängen ein. `usecase.puml` beschreibt stattdessen eine gültige Anmeldung als Vorbedingung. Das passt zum geforderten vorherigen Anmelden, ohne eine erneute Anmeldung bei jedem Vorgang zu verlangen; fehlende Include-Pfeile sind hier daher kein fachlicher Fehler.
- **Extend:** In beiden Diagrammen zeigt der Pfeil richtig von der optionalen Warteliste zum Buchen; die Bedingung „Sprechstunde ausgebucht“ ist durch Beschreibung 1 gedeckt. Die Referenz benennt einen Erweiterungspunkt und verweist darauf, verwendet dafür allerdings denselben Text wie für die Bedingung. In `usecase.puml` fehlte vor der Korrektur ein ausdrücklich benannter Erweiterungspunkt im Basis-Use-Case.
- **Externer Anmeldedienst:** Beide Diagramme zeigen den Anmeldedienst korrekt außerhalb der Systemgrenze als Akteur, verbunden mit der Prüfung innerhalb des Terminplaners. Die Referenz lässt direkte Akteurverbindungen zur Anmeldung weg; `usecase.puml` zeigt die drei anmeldenden Rollen ausdrücklich.

**Meine Korrektur in `usecase.puml`:** Genau eine fachliche Stelle verbessert: Die Wartelisten-Erweiterung erhält im Basis-Use-Case „Freies Zeitfenster buchen“ den Erweiterungspunkt „Verfügbarkeit prüfen“; die bestehende Extend-Beziehung verweist nun darauf. Die Bedingung bleibt „Sprechstunde ausgebucht“. Damit sind die Stelle im Buchungsablauf und die Bedingung für die optionale Erweiterung getrennt und eindeutig dargestellt. Alle übrigen Modellierungsentscheidungen bleiben unverändert.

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
