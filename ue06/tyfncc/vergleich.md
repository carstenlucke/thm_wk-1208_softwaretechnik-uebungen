# Von Hand und mit dem Agenten — Terminplaner für die THM

<!-- Aufgaben 1 bis 4 des Übungsblatts und „Vor der nächsten Vorlesung“.
     Ersetzen Sie jedes „…“ durch Ihre Angabe und fügen Sie so viele
     Zeilen hinzu, wie Sie benötigen. Löschen Sie die Kommentare, sobald
     Sie fertig sind. -->

## Aufgabe 1 — Use-Case-Diagramm

- **Erfundenes und Fehlendes:** Der Agent hat keine zusätzlichen
  Akteure oder unbegründeten Funktionen erfunden. In meinem
  Diagramm fehlt das Herunterladen der Buchung als iCal-Datei.
  Außerdem unterscheidet der Agent zwischen der Benachrichtigung
  der Studierenden und der Benachrichtigung der Lehrperson.

- **Use-Case oder Schritt:** Der Agent hat die Angabe von Datum,
  Beginn, Ende und Ort sowie die Aufteilung in 15-Minuten-Zeitfenster
  als Notiz dargestellt und nicht als eigenständige Use-Cases.
  Das ist sinnvoll, da diese zum Anlegen einer Sprechstunde gehören.

- **«include» und «extend»:** Ich habe die Warteliste als
  Include-Beziehung dargestellt. Der Agent verwendet richtigerweise
  eine Extend-Beziehung, da der Wartelisteneintrag nur unter
  bestimmten Bedingungen erfolgt. Der Erweiterungspunkt
  „Verfügbarkeit prüfen“ ist angegeben. Die Benachrichtigungen
  hat der Agent als Include-Beziehungen modelliert.
  Die Pfeile zeigen jeweils in die richtige Richtung.
  Meine Extend-Beziehungen für das Absagen und Stornieren
  sind dagegen nicht korrekt, da diese unabhängig vom
  eigentlichen Buchungsvorgang stattfinden.

- **Anmeldedienst:** Sowohl der Agent als auch ich haben den
  Anmeldedienst als externen Akteur dargestellt. Der Agent
  verbindet ihn jedoch ausschließlich mit der Anmeldung,
  während ich ihn auch mit anderen Use-Cases verbunden habe.

- **Zuordnung der Akteure:** In meinem Diagramm ist das
  Stornieren einer Buchung den Lehrenden zugeordnet.
  Der Agent ordnet es entsprechend der Beschreibung korrekt
  den Studierenden zu.

**Meine Korrektur in `usecase.puml`:** Ich habe die
Extend-Beziehung zwischen dem Wartelisteneintrag und dem
Buchen eines Zeitfensters um den ausdrücklichen Verweis
auf den Erweiterungspunkt „Verfügbarkeit prüfen“ ergänzt.
Dadurch wird deutlicher, an welcher Stelle die bedingte
Erweiterung stattfindet.

## Aufgabe 2 — Aktivitätsdiagramm

- Der Agent hat den Ablauf weitgehend genauso modelliert
  wie ich. Die Aktionen sind den beiden Partitionen korrekt
  zugeordnet.

- Die Verzweigung bei der Anmeldung wird korrekt
  zusammengeführt.

- Ist das ausgewählte Zeitfenster inzwischen vergeben,
  führt die Rückschleife korrekt zum erneuten Anzeigen
  der freien Zeitfenster.

- Die drei gleichzeitig ausgeführten Aktionen werden
  durch eine Gabelung und eine anschließende Vereinigung
  dargestellt.

- Im Gegensatz zu meiner Handzeichnung hat der Agent
  den Endknoten mit einem zusätzlichen Außenkreis
  korrekt dargestellt.

- Am Diagramm des Agenten waren keine fachlichen
  Korrekturen erforderlich. Die Warteliste wurde
  entsprechend Beschreibung 2 noch nicht berücksichtigt.

**Die Änderung um die Warteliste:**

Der Agent hat laut `git diff` ausschließlich die neue Verzweigung ergänzt
und den bisherigen Ablauf unverändert gelassen.

Die Verzweigung wurde korrekt nach dem Anzeigen der
freien Zeitfenster eingefügt. Die Studentin entscheidet,
ob sie das Wartelistenangebot annimmt. Bei Annahme
trägt der Terminplaner sie auf die Warteliste ein.

Sowohl bei Annahme als auch bei Ablehnung endet der
Ablauf in einem Endknoten. Das Beenden bei Ablehnung
wurde vom Agenten sinnvoll ergänzt, obwohl es nicht
ausdrücklich verlangt wurde.

Am Nein-Zweig der Prüfung, ob kein Zeitfenster mehr
frei ist, fehlt lediglich die Beschriftung „nein“.

## Aufgabe 3 — Klassendiagramm

Der Agent hat bereits ohne zusätzliche Regeln ein fachlich
korrektes Datenmodell erstellt. Auch die Generalisierung
und die Komposition wurden korrekt umgesetzt.

| Verstoß | ohne Regeln | mit Regeln |
|---|---|---|
| künstliche Schlüssel | 0 | 0 |
| technische statt fachlicher Datentypen | 0 | 0 |
| Erfundenes (Attribute, Klassen, Operationen) | 0 | 0 |
| fehlende oder abweichende Multiplizitäten | 0 | 0 |
| Assoziation statt Komposition | 0 | 0 |

**Was die Regeln behoben haben und was nicht:**

Da bereits der erste Entwurf keine Verstöße aufwies,
mussten durch die zusätzlichen Regeln keine Fehler
behoben werden. Auch der zweite Entwurf erfüllt alle
fünf Kriterien. Die Regeln haben die Anforderungen
an das Datenmodell ausdrücklich festgelegt und der
Agent hat diese bei der Erstellung berücksichtigt.

### Meine Regeln für Datenmodelle

- Verwende nur fachliche Schlüssel, die in der Beschreibung
  genannt werden.
- Verwende fachliche Datentypen wie Kennung, Uhrzeit oder Raum
  statt technischer Datentypen.
- Modelliere nur Klassen und Attribute, die sich aus der
  Beschreibung ergeben.
- Stelle das Datenmodell ohne Operationen dar.
- Gib an beiden Enden jeder Assoziation die Multiplizitäten
  entsprechend der Beschreibung an.
- Verwende eine Komposition, wenn Teile mit ihrem Ganzen
  gelöscht werden.
- Verwende Generalisierung, um gemeinsame Eigenschaften
  in einer Oberklasse zusammenzufassen.

## Aufgabe 4 — Zustandsdiagramm

| Abweichung laut Agent | Urteil | Begründung |
|---|---|---|
| Beim Sperren fehlt die Angabe der Lehrperson. | nicht berechtigt | Die Angabe des auslösenden Akteurs ist bei einem Zustandsübergang nicht zwingend erforderlich. |
| Beim Freigeben fehlt die Angabe der Lehrperson. | nicht berechtigt | Das Ereignis „freigeben“ beschreibt den Zustandsübergang ausreichend. |
| Beim Absagen der Sprechstunde fehlt die Angabe der Lehrperson. | nicht berechtigt | Die UML-Notation verlangt nicht zwingend die Angabe des auslösenden Akteurs. |
| Übergang von gebucht zu wahrgenommen verwendet „Beginn erreicht“ statt at(Beginn). | berechtigt | Ein absolutes Zeitereignis wird in UML durch at(Zeitpunkt) dargestellt. |
| Übergang von frei zu verfallen verwendet „Beginn erreicht“ statt at(Beginn). | berechtigt | Der Übergang wird durch das Erreichen eines festgelegten Zeitpunkts ausgelöst. |
| Übergang von gesperrt zu verfallen verwendet „Beginn erreicht“ statt at(Beginn). | berechtigt | Auch hier ist die UML-Notation für absolute Zeitereignisse anzuwenden. |

## Ein System, vier Sichten

### Was kommt mehrfach vor?

| Element | Use-Case | Aktivität | Klassen | Zustand |
|---|---|---|---|---|
| Zeitfenster | Zeitfenster buchen (Use-Case) | Zeitfenster auswählen, Verfügbarkeit prüfen (Aktionen) | Zeitfenster (Klasse) | Modelliertes Objekt mit seinen Zuständen |
| Lehrperson | Lehrende (Akteur), Lehrperson benachrichtigen (Use-Case) | Lehrperson benachrichtigen (Aktion) | Lehrperson (Klasse) | — |
| Studierende | Studierende (Akteur) | Studentin (Partition) | Studierende (Klasse) | — |
| Sprechstunde | Sprechstunde anlegen und absagen (Use-Cases) | Sprechstunde auswählen (Aktion) | Sprechstunde (Klasse) | Sprechstunde absagen (Ereignis) |
| Buchung | Zeitfenster buchen, Buchung stornieren (Use-Cases) | Buchung eintragen (Aktion) | Buchung (Klasse) | buchen, stornieren (Ereignisse), gebucht (Zustand) |
| Hochschulkonto | Mit Hochschulkonto anmelden (Use-Case) | Mit dem Hochschulkonto anmelden (Aktion) | Hochschulkonto (Klasse) | — |
| Sekretariat | Sekretariat (Akteur) | — | Sekretariat (Klasse) | — |
| Warteliste | Auf die Warteliste setzen lassen (Use-Case) | Warteliste anbieten, Studentin auf die Warteliste setzen (Aktionen) | — | — |
| Anliegen | — | Anliegen eintragen (Aktion) | anliegen (Attribut der Klasse Buchung) | — |
| Terminplaner | Terminplaner für die THM (Systemgrenze) | Terminplaner (Partition) | — | — |
| iCal-Datei | Buchung als iCal-Datei herunterladen (Use-Case) | Bestätigung mit iCal-Datei an die Studentin schicken (Aktion) | — | — |

### Wo passt es nicht zusammen?

- Die Lehrperson wird im Use-Case-Diagramm als „Lehrende“ bezeichnet, im Aktivitäts- und Klassendiagramm dagegen als „Lehrperson“.
- Studierende werden im Aktivitätsdiagramm als „Studentin“ bezeichnet, während im Use-Case- und Klassendiagramm „Studierende“ verwendet wird.
- Im Klassendiagramm besitzt die Klasse Zeitfenster kein Attribut für ihren Zustand. Die im Zustandsdiagramm dargestellten Zustände können daher im Datenmodell nicht ausdrücklich gespeichert werden.
- Die Warteliste kommt im Use-Case- und Aktivitätsdiagramm vor, wird aber im Klassendiagramm nicht modelliert.
- Das Sperren und Freigeben eines Zeitfensters ist im Zustandsdiagramm enthalten, besitzt jedoch keine entsprechenden Use-Cases im Use-Case-Diagramm.

Die Unterschiede sind teilweise darauf zurückzuführen, dass die vier Diagramme auf unterschiedlichen Beschreibungen desselben Systems basieren.

### Aus „Zeitfenster“ wird „Termin“

**Stellen:** 12 in 3 Dateien

- usecase.puml: 2 Stellen
- aktivitaet.puml: 7 Stellen
- klassen.md: 3 Stellen
- zustand.md: 0 Stellen

Da die Diagramme unabhängig voneinander in einzelnen Dateien gespeichert sind, müsste die Umbenennung an mehreren Stellen vorgenommen werden. Bei einem gemeinsamen Modell könnte das Element zentral umbenannt werden.