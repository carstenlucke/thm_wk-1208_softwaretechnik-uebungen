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