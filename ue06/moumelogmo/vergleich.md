# Von Hand und mit dem Agenten — Terminplaner für die THM

<!-- Aufgaben 1 bis 4 des Übungsblatts und „Vor der nächsten Vorlesung“.
     Ersetzen Sie jedes „…“ durch Ihre Angabe und fügen Sie so viele
     Zeilen hinzu, wie Sie benötigen. Löschen Sie die Kommentare, sobald
     Sie fertig sind. -->

## Aufgabe 1 — Use-Case-Diagramm

Erfundenes und Fehlendes: Der Agent hat keine zusätzlichen Akteure oder Use-Cases erfunden. Die wesentlichen Funktionen aus Beschreibung 1 sind sowohl in meiner Zeichnung als auch im Diagramm des Agenten enthalten.


Use-Case oder Schritt: Der Agent hat einzelne Handlungsschritte, wie die Auswahl eines Zeitfensters oder die Eingabe des Datums, nicht als eigenständige Use-Cases modelliert.


«include» und «extend»: Die Beziehungen stimmen weitgehend mit meiner Zeichnung überein. Der Agent hat den Erweiterungspunkt „ausgebucht“ innerhalb des Use-Cases „Zeitfenster buchen“ dargestellt. In meiner Zeichnung steht dessen Bezeichnung außerhalb der Ellipse.


Anmeldedienst: Der Agent hat den Anmeldedienst des Rechenzentrums als externen Akteur modelliert und mit dem Use-Case „Anmelden“ verbunden.



**Meine Korrektur in `usecase.puml`:** 

Ich habe die Verbindung zwischen dem Use-Case
„Anmelden“ und dem externen Anmeldedienst geändert,
um die grafische Anordnung des Diagramms zu verbessern.
Die fachliche Bedeutung der Beziehung bleibt unverändert.

## Aufgabe 2 — Aktivitätsdiagramm

**Vergleich mit meiner Zeichnung:**

- **Verzweigung und Zusammenführung:** Der Agent hat die Verzweigung bei der Anmeldung und die anschließende Zusammenführung korrekt modelliert.
- **Rückweg:** Im Gegensatz zu meiner Zeichnung enthält das Diagramm des Agenten eine Schleife. Ist das ausgewählte Zeitfenster inzwischen vergeben, werden die freien Zeitfenster erneut angezeigt.
- **Fehlende Aktionen:** In meiner Zeichnung fehlen das Eintragen des Anliegens und die erneute Prüfung der Verfügbarkeit nach der Auswahl eines Zeitfensters.
- **Gabelung und Vereinigung:** Der Agent hat alle drei parallelen Aktionen korrekt dargestellt und anschließend durch einen Vereinigungsknoten zusammengeführt. In meiner Zeichnung wurde die Bestätigung mit iCal-Datei versehentlich doppelt dargestellt.
- **Zusätzliche Modellierung:** Meine Zeichnung enthält eine Prüfung der Gültigkeit der Anmeldung, die in Beschreibung 2 nicht ausdrücklich gefordert wird.

**Meine Korrektur in `aktivitaet.puml`:**

Eine Korrektur war nicht erforderlich, da das generierte Diagramm den in Beschreibung 2 beschriebenen Ablauf korrekt abbildet.


**Die Änderung um die Warteliste:** 

Der Agent hat ausschließlich die für die Warteliste erforderlichen Codezeilen ergänzt. Dies ist anhand von git diff erkennbar, da keine bestehenden Codezeilen gelöscht oder verändert wurden.

Die neue Verzweigung wurde unmittelbar nach dem Anzeigen der freien Zeitfenster eingefügt. Sind keine Zeitfenster verfügbar, bietet der Terminplaner der Studentin die Warteliste an. Nimmt sie das Angebot an, wird sie auf die Warteliste gesetzt. Lehnt sie es ab, endet der Ablauf ebenfalls.

Beide Pfade werden vor dem Endknoten zusammengeführt. Der ursprüngliche Buchungsablauf einschließlich der Schleife sowie der Gabelung und Vereinigung bleibt unverändert.

Der Agent hat selbstständig entschieden, dass der Ablauf auch bei Ablehnung der Warteliste endet, obwohl dieser Fall im Änderungsauftrag nicht ausdrücklich beschrieben wurde.

## Aufgabe 3 — Klassendiagramm

| Verstoß | ohne Regeln | mit Regeln |
|---|---|---|
| künstliche Schlüssel | 0 | 0 |
| technische statt fachlicher Datentypen | 0 | 0 |
| Erfundenes (Attribute, Klassen, Operationen) | 0 | 0 |
| fehlende oder abweichende Multiplizitäten | 2 | 1 |
| Assoziation statt Komposition | 0 | 0 |

**Was die Regeln behoben haben und was nicht:** 

Durch die Regeln wurde die fehlende Multiplizität an der Komposition zwischen Sprechstunde und Zeitfenster ergänzt.

Die fehlerhafte Multiplizität zwischen Sekretariat und Lehrperson wurde jedoch nicht korrigiert. Der Agent hat im Diagramm weiterhin „1“ statt „0..1“ angegeben, obwohl er in seinen Erläuterungen die korrekte Multiplizität nennt.

Die Regel ist eindeutig formuliert. Der Agent hat sie zwar verstanden, aber nicht konsequent umgesetzt.

### Meine Regeln für Datenmodelle

- Verwende ausschließlich fachlich begründete Schlüssel, die in der Beschreibung genannt werden.
- Verwende fachliche Datentypen wie Kennung, Datum, Uhrzeit oder Raum.
- Modelliere ausschließlich die in der Beschreibung genannten Klassen und Attribute.
- Stelle das Datenmodell ohne Operationen dar.
- Gib an beiden Enden jeder Assoziation und Komposition die fachlich korrekten Multiplizitäten an.
- Verwende eine Komposition, wenn die Teile mit dem Ganzen gelöscht werden.
- Verwende Generalisierungen für gemeinsame Eigenschaften verwandter Klassen.



## Aufgabe 4 — Zustandsdiagramm

| Abweichung laut Agent | Urteil | Begründung |
|---|---|---|
| Auslöser „anlegen“ an der Initialtransition | berechtigt | Eine Initialtransition darf keinen Auslöser besitzen. |
| Guard „> 2h vor Beginn“ | berechtigt | Die Bedingung muss eindeutig formuliert sein und eine Stornierung genau zwei Stunden vor Beginn erlauben. |
| „Beginn erreicht“ nicht als Zeitereignis notiert | berechtigt | Der Übergang wird durch das Erreichen eines bestimmten Zeitpunkts ausgelöst und muss als Zeitereignis modelliert werden. |

## Ein System, vier Sichten

<!-- Vor der nächsten Vorlesung. -->

### Was kommt mehrfach vor?

| Element | Use-Case | Aktivität | Klassen | Zustand |
|---|---|---|---|---|
| Studierende | Studierende (Akteur) | Studentin (Partition) | Studierende (Klasse) | – |
| Lehrperson | Lehrende (Akteur) | Lehrperson benachrichtigen (Aktion) | Lehrperson (Klasse) | – |
| Sekretariat | Sekretariat (Akteur) | – | Sekretariat (Klasse) | – |
| Sprechstunde | Sprechstunde anlegen / absagen (Use-Cases) | Sprechstunde auswählen (Aktion) | Sprechstunde (Klasse) | absagen (Ereignis) |
| Zeitfenster | Zeitfenster buchen (Use-Case) | Freies Zeitfenster auswählen (Aktion) | Zeitfenster (Klasse) | Modelliertes Objekt |
| Buchung | Buchung stornieren (Use-Case) | Buchung eintragen (Aktion) | Buchung (Klasse) | buchen / stornieren (Ereignisse), gebucht (Zustand) |
| Warteliste | Auf Warteliste setzen (Use-Case) | Studentin auf die Warteliste setzen (Aktion) | – | – |
| Hochschulkonto | Anmelden (Use-Case) | Mit dem Hochschulkonto anmelden (Aktion) | Kennung und Name in Person (Attribute) | – |

### Wo passt es nicht zusammen?

- Die Bezeichnungen sind nicht einheitlich: Im Use-Case-Diagramm heißt der Akteur „Studierende“, im Aktivitätsdiagramm dagegen „Studentin“.

- Im Use-Case-Diagramm wird der Akteur als „Lehrende“ bezeichnet, während im Klassendiagramm die Bezeichnung „Lehrperson“ verwendet wird.

- Die Warteliste kommt im Use-Case- und im Aktivitätsdiagramm vor, wird jedoch im Klassendiagramm nicht modelliert.

- Die Zustände „frei“, „gebucht“, „gesperrt“, „abgesagt“, „wahrgenommen“ und „verfallen“ werden im Zustandsdiagramm dargestellt. Die Klasse „Zeitfenster“ besitzt jedoch kein Attribut zur Speicherung des Zustands.

- Das Zustandsdiagramm verwendet den Zeitpunkt „Beginn“ für zeitabhängige Übergänge. Die Klasse „Zeitfenster“ enthält jedoch kein entsprechendes Attribut.

### Aus „Zeitfenster“ wird „Termin“

**Stellen:** 15 in 4 Dateien (ohne die zweite Version des Klassendiagramms). Einschließlich `klassen-regeln.md` sind es 23 Stellen in 5 Dateien.
