# Von Hand und mit dem Agenten — Terminplaner für die THM

## Aufgabe 1 — Use-Case-Diagramm

- Im Agentendiagramm fehlte die Möglichkeit, sich beim Buchen auf eine Warteliste setzen zu lassen.

**Meine Korrektur in `usecase.puml`:**
Ich habe „Auf Warteliste setzen“ als Erweiterung von „Zeitfenster buchen“ mit `<<extend>>` ergänzt.


## Aufgabe 2 — Aktivitätsdiagramm

- Der ursprüngliche Ablauf berücksichtigte nicht den Fall, dass kein freies Zeitfenster mehr verfügbar ist.
- Die Verfügbarkeitsprüfung nach der Auswahl eines Zeitfensters war bereits vorhanden.

**Die Änderung um die Warteliste:**
Der Agent ergänzte nach der Anzeige der freien Zeitfenster eine Entscheidung, ob ein freies Zeitfenster verfügbar ist. Wenn keines verfügbar ist, kann die Studentin wählen, ob sie auf die Warteliste gesetzt werden möchte. Bei Zustimmung trägt der Terminplaner sie ein; anschließend endet der Ablauf. Bei Ablehnung endet er ebenfalls. Der bisherige Buchungsablauf bleibt unverändert.

## Aufgabe 3 — Klassendiagramm

| Verstoß | ohne Regeln | mit Regeln |
|---|---:|---:|
| künstliche Schlüssel | 0 | 0 |
| technische statt fachlicher Datentypen | 0 | 0 |
| Erfundenes (Attribute, Klassen, Operationen) | 0 | 0 |
| fehlende oder abweichende Multiplizitäten | 0 | 0 |
| Assoziation statt Komposition | 0 | 0 |

**Was die Regeln behoben haben und was nicht:**
Das erste Klassendiagramm enthielt bereits keine Verstöße gegen die Modellierungsregeln. Die Regeln führten deshalb zu keinen inhaltlichen Änderungen im zweiten Diagramm.

### Meine Regeln für Datenmodelle

- Verwende nur Klassen, die sich aus der Aufgabenbeschreibung ergeben.
- Ergänze keine künstlichen Schlüssel oder nicht genannten Attribute.
- Verwende fachliche Datentypen statt technischer Standardtypen.
- Verwende keine Operationen im Datenmodell.
- Stelle gemeinsame Eigenschaften durch Vererbung dar, wenn mehrere Klassen diese gemeinsam besitzen.
- Gib bei jeder Assoziation die Multiplizitäten an beiden Enden an.
- Verwende Komposition, wenn ein Teilobjekt mit seinem Ganzen gelöscht wird.


## Aufgabe 4 — Zustandsdiagramm

| Abweichung laut Agent | Urteil | Begründung |
|---|---|---|
| Übergänge von Abgesagt, Wahrgenommen und Verfallen zum Endzustand `[*]` | Nicht berechtigt | Die drei Zustände sind terminal und besitzen keine ausgehenden Übergänge. Der Übergang zum UML-Endzustand stellt das Ende des Zustandsablaufs korrekt dar. |

## Ein System, vier Sichten

### Was kommt mehrfach vor?

| Element | Use-Case | Aktivität | Klassen | Zustand |
|---|---|---|---|---|
| Sprechstunde | anlegen, absagen | auswählen | Sprechstunde | — |
| Zeitfenster | buchen, stornieren | anzeigen, auswählen, Verfügbarkeit prüfen | Zeitfenster | Frei, Gebucht, Gesperrt |
| Buchung | Zeitfenster buchen, Buchung stornieren | Buchung eintragen | Buchung | Gebucht, Wahrgenommen |
| Hochschulkonto | Anmelden | Mit Hochschulkonto anmelden | — | — |
| Warteliste | Auf Warteliste setzen | Studentin auf Warteliste eintragen | — | — |

### Wo passt es nicht zusammen?

Die Warteliste kommt im Use-Case- und Aktivitätsdiagramm vor, wird aber im Klassendiagramm nicht als eigene Klasse dargestellt. Im Zustandsdiagramm gibt es ebenfalls keinen eigenen Wartelisten-Zustand. Die Warteliste wird dort als zusätzlicher Ablauf und nicht als Zustand eines Zeitfensters behandelt.

### Aus „Zeitfenster“ wird „Termin“

Der Begriff „Zeitfenster“ kommt in den digitalen Modellen vor. Bei einer Umbenennung in „Termin“ müssten die Bezeichnungen in folgenden Dateien angepasst werden:

**Stellen:** `usecase.puml`, `aktivitaet.puml`, `klassen.md`, `klassen-regeln.md` und `zustand.md` — insgesamt 5 Dateien.

**Korrektur nach der Prüfung:**
Die Zustände Frei, Gebucht und Gesperrt sind im Oberzustand „angeboten“ zusammengefasst. Dadurch gelten gemeinsame Übergänge, insbesondere die Absage der Sprechstunde, für alle drei Unterzustände.
