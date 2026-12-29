# Von Hand und mit dem Agenten — Terminplaner für die THM

## Aufgabe 1 — Use-Case-Diagramm

- Die Handzeichnung und die digitale Fassung zeigen dieselben vier Akteure: Studierende, Lehrende, Sekretariat und den externen Anmeldedienst. Der Dienst steht außerhalb der Systemgrenze und ist mit „Anmelden“ verbunden.
- In der Handzeichnung sind die beiden Benachrichtigungen eigene Use-Cases. Der vorbereitete digitale Entwurf enthielt sie nur als Notizen. In der geprüften Fassung werden sie entsprechend Beschreibung 1 und der Kontrollfrage des Übungsblatts als verpflichtende `«include»`-Beziehungen dargestellt: Absagen bindet die Benachrichtigung der gebuchten Studierenden ein, Stornieren die Benachrichtigung der Lehrperson.
- Auf dem Foto ist kein eindeutig beschrifteter `«extend»`-Pfeil von der Warteliste zum Buchen mit Erweiterungspunkt erkennbar. Digital zeigt er von „Auf Warteliste setzen“ zu „Zeitfenster buchen“; dort steht der Erweiterungspunkt „ausgebucht“. Der Wartelistenfall ist optional und bedingt, also kein verpflichtendes `«include»`.
- Durchgezogene Linien verbinden Akteure und Use-Cases. Gestrichelte, gerichtete Linien mit `«include»` bzw. `«extend»` verbinden Use-Cases. Die Pfeile eines `«include»` zeigen auf den eingebundenen Use-Case.
- „Zeitfenster auswählen“ ist kein zusätzlicher Use-Case, sondern ein Schritt beim Buchen. Die Aufteilung in 15-Minuten-Fenster und die Einschränkung auf betreute Lehrende stehen als Details beim Anlegen. Nicht geforderte Funktionen wie Profilbearbeitung wurden nicht ergänzt.
- Die vier verändernden Use-Cases binden „Anmelden“ ein. Die Notiz präzisiert, dass eine gültige Sitzung genügt. Alternativ wäre die Anmeldung als Vorbedingung in der Use-Case-Spezifikation möglich; der Anmeldedienst bleibt in beiden Varianten ein externer Akteur. Für den iCal-Download nennt Beschreibung 1 keine zusätzliche Anmeldepflicht.

**Korrektur in `usecase.puml`:** Die Benachrichtigungen wurden aus bloßen Notizen in zwei eingebundene Use-Cases überführt. Außerdem wurden die direkte Verbindung der Studierenden zur Warteliste sowie die Details zum Anlegen ergänzt. So sind die Pflichtreaktionen und die bedingte Erweiterung ausdrücklich unterscheidbar.

## Aufgabe 2 — Aktivitätsdiagramm

- In der Handzeichnung endet der Ja-Pfeil bei „Bereits angemeldet?“ ohne Verbindung zur Anzeige der freien Zeitfenster. Ebenso ist der Ja-Pfeil bei „Zeitfenster vergeben?“ nicht zurückgeführt. Im digitalen Modell führt der erste Weg nach dem Zusammenführungsknoten weiter; die Wiederholung führt bei einer inzwischen vergebenen Auswahl zurück zur Anzeige der freien Zeitfenster.
- Die Bahnen heißen digital „Studentin“ und „Terminplaner“. Auswahl und Anliegen liegen bei der Studentin, Verfügbarkeitsprüfung, Buchung und Benachrichtigungen beim Terminplaner. Die rechte Bahn ist im Foto nicht beschriftet.
- Die Handzeichnung deutet die drei gleichzeitigen Aktionen durch verzweigte Linien an. Digital stehen dafür `fork`, zweimal `fork again` und `end fork`: Der Ablauf endet erst, wenn Bestätigung mit iCal-Datei, Benachrichtigung und Kennzeichnung als gebucht abgeschlossen sind. Die iCal-Datei fehlt im Text der handschriftlichen Bestätigungsaktion.
- Der Ausgangsstand ohne Warteliste wurde im Commit `abfce77` festgehalten. Er folgt Beschreibung 2; ein zusätzlicher Prüfschritt über den Anmeldedienst aus Beschreibung 1 wurde nicht aufgenommen.

**Die Änderung um die Warteliste:** Commit `facee50` ergänzt ausschließlich neun Zeilen unmittelbar nach „Zeigt freie Zeitfenster“. Sind keine frei, bietet das System die Warteliste an. Bei Zustimmung trägt es die Studentin ein; danach endet dieser Weg. Auch bei Ablehnung endet der Vorgang, ohne Buchung und ohne Wartelisteneintrag. Der normale Buchungsweg und seine parallelen Aktionen bleiben unverändert. Der geprüfte Git-Diff enthält keine Löschungen und keine anderen Umstellungen. Da die Verzweigung innerhalb der Wiederholung liegt, greift sie auch dann, wenn nach einer konkurrierenden Buchung gar kein Fenster mehr frei ist.

## Aufgabe 3 — Klassendiagramm

Die Zählung bezieht sich auf die beiden tatsächlich abgegebenen digitalen Fassungen, nicht auf die Handzeichnung. Pro Attribut wird ein technischer Datentyp als ein Verstoß gezählt.

| Verstoß | ohne Regeln | mit Regeln |
|---|---:|---:|
| künstliche Schlüssel | 0 | 0 |
| technische statt fachlicher Datentypen | 12 | 0 |
| Erfundenes (Attribute, Klassen, Operationen) | 0 | 0 |
| fehlende oder abweichende Multiplizitäten | 0 | 0 |
| Assoziation statt Komposition | 0 | 0 |

**Was die Regeln behoben haben und was nicht:** `klassen.md` ist der vorhandene erste Entwurf mit zwölf technischen Attributtypen: achtmal `string`, einmal `Date`, zweimal `Time` und einmal `DateTime`. `klassen-regeln.md` ersetzt sie durch fachliche Typen. Es gibt in beiden Fassungen sieben Klassen, keine künstlichen Schlüssel und keine Operationen. Die Generalisierungen, fünf Assoziationen mit jeweils zwei Multiplizitäten und die Komposition waren bereits im ersten digitalen Entwurf vorhanden.

Die Handzeichnung verwendet bereits fachliche Typen. Zwischen Sprechstunde und Zeitfenster ist dort jedoch nur eine Linie ohne erkennbare ausgefüllte Raute zu sehen. Digital steht die Raute an der Sprechstunde, denn das Zeitfenster wird mit ihr gelöscht. Die Generalisierungspfeile zeigen digital mit hohlem Dreieck zur Oberklasse Person; auf dem Foto wirken die Pfeilspitzen ausgefüllt.

„Mehrere Lehrende“ wird wie in der Handzeichnung als `1..*` ausgelegt. Die Untergrenze ist damit eine ausdrücklich benannte Modellierungsannahme; bei strikt mindestens zwei wäre `2..*` erforderlich. Diese Auslegungsfrage wird durch Regeln allein nicht entschieden. Kennung und Name des Hochschulkontos stehen direkt an Person; ein separates Kontoobjekt ist in dieser Sicht nicht erforderlich.

### Meine Regeln für Datenmodelle

- Verwende ausschließlich fachliche Klassen, Attribute und Beziehungen, die Beschreibung 3 begründet; ergänze keine künstlichen Schlüssel, Hilfsattribute oder Operationen.
- Verwende fachliche Datentypen wie Hochschulkennung, Personenname, Datum, Uhrzeit, Raum und Anliegen statt `string`, `int` oder `DateTime`.
- Modelliere Lehrperson und Studierende als Spezialisierungen von Person. Sekretariat ist eine Organisationseinheit, keine Unterklasse von Person.
- Gib an beiden Enden jeder Assoziation Multiplizitäten an: pro Sprechstunde genau eine Lehrperson, pro Lehrperson `0..*` Sprechstunden; pro Zeitfenster genau eine Sprechstunde, pro Sprechstunde `1..*` Zeitfenster.
- Ordne jeder Buchung genau ein Zeitfenster und genau eine studierende Person zu. Ein Zeitfenster hat `0..1` Buchungen; eine studierende Person hat `0..*` Buchungen.
- Ordne einer Lehrperson `0..1` Sekretariate zu. Verwende für die vom Sekretariat betreuten Lehrpersonen `1..*` und benenne die Auslegung von „mehrere“.
- Verwende zwischen Sprechstunde und Zeitfenster eine Komposition mit der ausgefüllten Raute an der Sprechstunde.
- Lasse Zeitfenster ohne Attribute, weil Beschreibung 3 keine nennt. Übernimm keine Eigenschaften aus anderen Beschreibungen in dieses Datenmodell.

## Aufgabe 4 — Zustandsdiagramm

Geprüft wurden die Handzeichnung und die vorbereitete digitale Fassung gegen Beschreibung 4. Die Bewertung bezieht sich jeweils auf die ausdrücklich genannte Fassung; das Foto bleibt unverändert.

| Abweichung laut Agent | Urteil | Begründung |
|---|---|---|
| In der Handzeichnung steht „Zeitfenster angelegt“ am Startübergang. Als auslösendes Ereignis wäre dies an dieser Stelle falsch. | Berechtigt, wenn als Trigger gelesen. | Ein Übergang vom Initialknoten hat keinen Trigger. Digital ist er unbeschriftet; das Anlegen begründet den Beginn des Lebenszyklus. |
| Die Stornobedingung steht im Foto als Fließtext statt als Guard in eckigen Klammern. | Berechtigt. | Die zeitliche Einschränkung gehört an `gebucht → frei`; digital steht dort `[jetzt <= Beginn - 2 Stunden]`. |
| Die vorbereitete Mermaid-Fassung erlaubte Stornieren nur „mehr als 2 h vor Beginn“. | Berechtigt. | „Bis zwei Stunden vor Beginn“ umfasst den Grenzzeitpunkt. Die korrigierte Bedingung lässt genau zwei Stunden zu. |
| Der Oberzustand „angeboten“ fehlt in Handzeichnung und vorbereitetem Entwurf. | Als fehlende Zusammenfassung berechtigt, als fehlendes Verhalten nicht berechtigt. | Drei einzelne Absageübergänge decken das Verhalten bereits ab. Der gemeinsame Oberzustand setzt die geforderte Zusammenfassung übersichtlicher um und ersetzt diese drei Pfeile. |

Die digitale Fassung verwendet zusätzlich `at(Beginn)` für das Zeitereignis. Die Beschriftung „Beginn erreicht“ im Foto beschreibt denselben Sachverhalt verständlich; allein diese Wortwahl ist kein fehlendes Verhalten. Frei und gesperrt führen bei Beginn zu verfallen, gebucht zu wahrgenommen. Die drei abschließenden Zustände haben keine weiteren fachlichen Übergänge.

## Ein System, vier Sichten

### Was kommt mehrfach vor?

| Element | Use-Case | Aktivität | Klassen | Zustand |
|---|---|---|---|---|
| Zeitfenster | „Zeitfenster buchen“ (Use-Case), Aufteilung beim Anlegen (Notiz) | anzeigen, auswählen, prüfen und als gebucht markieren (Aktionen) | `Zeitfenster` (Klasse) | modelliertes Objekt mit frei, gebucht, gesperrt usw. als Zuständen |
| Studierende | Akteur | „Studentin“ (Bahn), Empfängerin der Bestätigung | `Studierende` (Klasse) | — |
| Lehrperson | „Lehrende“ (Akteur), Empfängerin einer Benachrichtigung | Empfängerin der Benachrichtigung (Aktion) | `Lehrperson` (Klasse) | Auslöserin von sperren, freigeben und absagen (Übergangsbeschriftungen) |
| Sprechstunde | anlegen und absagen (Use-Cases) | auswählen (Aktion) | `Sprechstunde` (Klasse) | Absage der Sprechstunde (Ereignis) |
| Buchung | buchen und stornieren (Use-Cases) | eintragen (Aktion) | `Buchung` (Klasse) | buchen/stornieren (Ereignisse), gebucht (Zustand des Zeitfensters) |
| Anmeldung | eingebundener Use-Case und externer Anmeldedienst | bedingte Aktion mit Hochschulkonto | Kennung und Name an Person (Attribute) | — |
| Warteliste | bedingte Erweiterung des Buchens | anbieten und Eintrag vornehmen (Aktionen) | — | — |
| iCal-Datei | herunterladen (Use-Case) | mit Bestätigung senden (Aktion) | — | — |

### Wo passt es nicht zusammen?

- Die Warteliste kommt in Use-Case und erweitertem Ablauf vor, aber Beschreibung 3 nennt keine Klasse dafür. Für ein vollständiges Gesamtmodell fehlen die Daten der Wartelisteneinträge; sie werden in der auf Beschreibung 3 beschränkten Sicht nicht stillschweigend erfunden.
- Das Zustandsmodell benötigt den Beginnzeitpunkt des einzelnen Zeitfensters. Beschreibung 3 nennt Beginn und Ende nur an der Sprechstunde; eine Lage oder Reihenfolge ihrer 15-Minuten-Fenster ist nicht ausdrücklich gespeichert. Das ist eine Lücke, die für eine spätere Umsetzung geklärt werden muss.
- Der Zustand gesperrt und die entsprechenden Übergänge haben in Beschreibung 1 keinen eigenen Use-Case. Beschreibung 3 enthält außerdem kein Zustandsattribut. Die Sichten sind deshalb unterschiedlich vollständig, ohne dass man das Attribut ungefragt ergänzen sollte.
- Die Stornofrist von zwei Stunden steht nur im Zustandsmodell. Der Use-Case „Buchung stornieren“ müsste diese Bedingung in seiner ausführlichen Spezifikation berücksichtigen.
- „Lehrende“ und „Lehrperson“ sowie „Studierende“ und „Studentin“ bezeichnen dieselben beteiligten Rollen in unterschiedlichen Formen. Eine gemeinsame Begriffsliste würde die Zuordnung vereinfachen.
- iCal-Download und automatischer Versand ergänzen einander; sie sind kein Widerspruch. Ebenso beschreibt „gebucht“ den Zustand des Zeitfensters, nicht einen Zustand des Buchungsobjekts.

### Aus „Zeitfenster“ wird „Termin“

**Stellen:** **17 Vorkommen in 5 digitalen Modelldateien**. Gezählt wird die Zeichenfolge `Zeitfenster` einschließlich gebeugter Formen in der gesamten Datei, also auch in Überschriften und Erläuterungen: `usecase.puml` 2, `aktivitaet.puml` 6, `klassen.md` 3, `klassen-regeln.md` 4 und `zustand.md` 2. Die Klassendiagramme zählen als zwei getrennte Fassungen. Die entsprechenden neuen Formen wären beispielsweise „Termin“ und „Termins“.

Die Vergleichsnotizen sind bei dieser Modellzählung nicht enthalten und müssten sprachlich ebenfalls angepasst werden. In den vier Fotos wären die handschriftlichen Beschriftungen betroffen; die ursprünglichen Abgabefotos bleiben als Vergleichsgrundlage unverändert.
