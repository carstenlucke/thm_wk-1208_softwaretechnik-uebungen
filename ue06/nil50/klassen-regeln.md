# Modellierungsregeln für das Klassendiagramm des Terminplaners

Bezug: Beschreibung 3 in [`../fall.md`](../fall.md). Geprüftes Diagramm:
[`klassen.md`](klassen.md).

Die Regeln sind als Anweisungen formuliert. Jede Regel nennt die Stelle in
Beschreibung 3, aus der sie folgt. Wo der Text eine Auslegung zulässt, steht
die gewählte Auslegung dabei.

## Bezugstext: die Sätze aus Beschreibung 3

- **S1:** „Jede Person im Terminplaner hat ein Hochschulkonto mit Kennung und
  Namen.“
- **S2:** „Lehrende führen zusätzlich einen Titel, Studierende einen
  Studiengang.“
- **S3:** „Eine Lehrperson bietet beliebig viele Sprechstunden an; jede
  Sprechstunde gehört zu genau einer Lehrperson.“
- **S4:** „Eine Sprechstunde hat ein Datum, einen Beginn, ein Ende und einen
  Ort und besteht aus mindestens einem Zeitfenster.“
- **S5:** „Ein Zeitfenster gehört zu genau einer Sprechstunde und wird mit ihr
  gelöscht.“
- **S6:** „Für jedes Zeitfenster gibt es höchstens eine Buchung.“
- **S7:** „Eine Buchung nennt die Studentin oder den Studenten, welche gebucht
  haben, den Zeitpunkt der Buchung und das Anliegen.“
- **S8:** „Ein Sekretariat hat eine Bezeichnung und einen Raum und betreut
  mehrere Lehrende; jede Lehrperson wird von höchstens einem Sekretariat
  betreut.“

## A. Grundregeln für das Datenmodell

1. **Nur Fachliches aus Beschreibung 3.** Nimm genau die dort genannten
   Klassen, Attribute und Beziehungen auf. Erfinde keine Attribute, Klassen
   oder Operationen und lasse keine genannten weg. (S1–S8)
2. **Keine künstlichen Schlüssel.** Modelliere kein `id`, keine UUID und
   keinen technischen Primärschlüssel. Eine fachliche Kennung wie `kennung`
   bleibt, weil der Text sie nennt. (S1)
3. **Fachliche Datentypen.** Schreibe an jedes Attribut einen fachlichen Typ,
   z. B. `Kennung`, `Name`, `Titel`, `Studiengang`, `Datum`, `Uhrzeit`, `Ort`,
   `Zeitpunkt`, `Anliegen`, `Bezeichnung` oder `Raum`. Verwende keine
   technischen Typen wie `string`, `int` oder `date`. (S1–S8)
4. **Keine Operationen.** Ein Datenmodell enthält keine Methoden. Es besteht
   aus Klassen, Attributen, Assoziationen, Multiplizitäten, Generalisierung
   und Komposition. (S1–S8; Beschreibung 3 nennt keine Operationen)
5. **Jede Assoziation an beiden Enden mit Multiplizität.** Schreibe an jedes
   Ende die Anzahl, die der Text nennt. Lies die Multiplizität vom
   gegenüberliegenden Ende: `A "m" -- "n" B` heißt, ein `A` ist mit `n`
   Objekten `B` verbunden und ein `B` mit `m` Objekten `A`. (S3–S8)
6. **Gemeinsames in eine Oberklasse.** Fasse die Merkmale, die für alle
   Personen gelten, in `Person` zusammen. `Lehrperson` und `Student` erben
   davon und ergänzen nur ihre zusätzlichen Attribute. (S1–S2)
7. **Ganze und Teile.** Verwende eine Komposition mit gefüllter Raute am
   Ganzen, wenn der Text sagt, dass die Teile mit dem Ganzen gelöscht werden.
   Verwende sonst eine einfache Assoziation. (S5)

## B. Klassen und Attribute

8. **Person:** `kennung : Kennung`, `name : Name`. Das Hochschulkonto ist die
   fachliche Identität der Person; seine beiden Angaben stehen als Attribute
   an `Person`, nicht als eigene Klasse. (S1)
9. **Lehrperson:** erbt von `Person` und ergänzt `titel : Titel`. (S2)
10. **Student:** erbt von `Person` und ergänzt `studiengang : Studiengang`.
    (S2)
11. **Sprechstunde:** `datum : Datum`, `beginn : Uhrzeit`, `ende : Uhrzeit`,
    `ort : Ort`. (S4)
12. **Zeitfenster:** keine eigenen Attribute, solange Beschreibung 3 keine
    nennt. (S4–S5)
13. **Buchung:** `zeitpunkt : Zeitpunkt`, `anliegen : Anliegen`. (S7)
14. **Sekretariat:** `bezeichnung : Bezeichnung`, `raum : Raum`. (S8)

## C. Assoziationen, Multiplizitäten und Komposition

15. **Lehrperson – Sprechstunde:** `Lehrperson "1" -- "0..*" Sprechstunde`.
    Eine Lehrperson bietet beliebig viele, auch keine Sprechstunde an; jede
    Sprechstunde gehört zu genau einer Lehrperson. (S3)
16. **Sprechstunde – Zeitfenster:** `Sprechstunde "1" *-- "1..*" Zeitfenster`.
    Komposition mit gefüllter Raute an `Sprechstunde`: Eine Sprechstunde
    besteht aus mindestens einem Zeitfenster; jedes Zeitfenster gehört zu
    genau einer Sprechstunde und wird mit ihr gelöscht. (S4–S5)
17. **Zeitfenster – Buchung:** `Zeitfenster "1" -- "0..1" Buchung`. Jedes
    Zeitfenster hat höchstens eine Buchung; jede Buchung gehört zu genau einem
    Zeitfenster. (S5–S6)
18. **Student – Buchung:** `Student "1" -- "0..*" Buchung`. Jede Buchung nennt
    genau eine Studentin oder einen Studenten; eine Studentin oder ein Student
    kann beliebig viele Buchungen haben. (S7)
19. **Sekretariat – Lehrperson:** `Sekretariat "0..1" -- "1..*" Lehrperson`.
    Ein Sekretariat betreut mehrere Lehrende; jede Lehrperson wird von
    höchstens einem Sekretariat betreut. (S8)

## D. Auslegung einzelner Formulierungen

- **„mehrere Lehrende“** wird hier als „mindestens ein Lehrender“ und damit
  als `1..*` gelesen. Wer „mehrere“ streng als „mehr als ein“ versteht, müsste
  `2..*` schreiben; das ist eine Auslegungsfrage, kein klarer Verstoß.
- **„Hochschulkonto“** wird nicht als eigene Klasse geführt, weil der Text
  dazu nur Kennung und Namen nennt und beides bereits die Person
  identifiziert. Eine eigene Klasse wäre nur nötig, wenn sie eigene Daten
  oder ein eigenes Verhalten hätte.
- **„Buchung“** ist keine Komposition des Zeitfensters: Der Text sagt nicht,
  dass eine Buchung mit dem Zeitfenster gelöscht wird. Die Assoziation mit
  `0..1` ist deshalb richtig.
