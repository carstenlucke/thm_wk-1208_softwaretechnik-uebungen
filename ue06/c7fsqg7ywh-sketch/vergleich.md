# Von Hand und mit dem Agenten — Terminplaner für die THM

## Aufgabe 1 — Use-Case-Diagramm

- In meiner Handskizze gibt es den allgemeinen Akteur „Benutzer“, außerdem Lehrende. Das Agentendiagramm differenziert die Akteure in Studierende, Lehrende, Sekretariat und Anmeldedienst. Sekretariat und Anmeldedienst fehlen in meiner Skizze, sind aber in der Beschreibung genannt.
- In meiner Skizze sind „Anmeldung“ und das Prüfen freier Zeitfenster als Use-Cases eingezeichnet. Das sind eher interne Schritte beziehungsweise Vorbedingungen. Umgekehrt ist „Sprechstunde“ allein kein Use-Case; das Ziel ist, eine Sprechstunde anzulegen oder abzusagen.
- Das Agentendiagramm hatte den Anmeldedienst als Akteur, aber zusätzlich „Mit Hochschulkonto anmelden“ als Use-Case. Anmelden ist hier eine Vorbedingung der betreffenden Use-Cases. Auch das Erzeugen der 15-Minuten-Zeitfenster ist ein interner Schritt beim Anlegen und deshalb kein eigener Use-Case.
- Die Warteliste ist eine optionale Erweiterung, wenn die Sprechstunde ausgebucht ist. Im ursprünglichen Agentendiagramm zeigte der `<<extend>>`-Pfeil in die falsche Richtung; außerdem fehlte der Erweiterungspunkt am Use-Case „Freies Zeitfenster buchen“.

**Meine Korrektur in `usecase.puml`:** Ich habe die Richtung des `<<extend>>`-Pfeils berichtigt, den Erweiterungspunkt „ausgebucht“ ergänzt und Anmeldung sowie das Erzeugen der Zeitfenster als Vorbedingung beziehungsweise internen Schritt statt als Use-Case modelliert. Der Anmeldedienst ist als externer Akteur mit den anmeldepflichtigen Use-Cases verbunden.

## Aufgabe 2 — Aktivitätsdiagramm

- Die drei Aktionen nach dem Eintragen der Buchung sind korrekt parallelisiert und anschließend zusammengeführt. Der Fehler lag im Rückweg: Wenn das gewählte Zeitfenster inzwischen vergeben war, zeigte das ursprüngliche Diagramm erneut freie Zeitfenster an, führte danach aber nicht zurück zur Auswahl. Ich habe daraus eine Schleife mit erneuter Prüfung gemacht.
- Die Warteliste gehört nicht zu Beschreibung 2, wurde aber im späteren Auftrag aus Aufgabe 1 ergänzt. Sie wird jetzt nur angeboten, wenn keine freien Zeitfenster mehr vorhanden sind. Bei Annahme wird die Studentin eingetragen; beide Ausgänge enden im Endknoten.

## Aufgabe 3 — Klassendiagramm

| Verstoß | ohne Regeln | mit Regeln |
|---|---:|---:|
| künstliche Schlüssel | 0 | 0 |
| technische statt fachlicher Datentypen | 0 | 0 |
| Erfundenes (Attribute, Klassen, Operationen) | 0 | 0 |
| fehlende oder abweichende Multiplizitäten | 0 | 0 |
| Assoziation statt Komposition | 0 | 0 |

**Was die Regeln behoben haben und was nicht:** Das Diagramm ohne Regeln ließ zunächst die fachlichen Datentypen an den Attributen weg; ich habe sie in `klassen.md` ergänzt. Bei der Prüfung des Ergebnisses mit Regeln fiel zunächst eine falsche Multiplizität auf: Ein Sekretariat betreut mehrere Lehrende (`1..*`), nicht null oder mehrere. Ich habe sie in `klassen-regeln.md` korrigiert. Die Tabelle beschreibt beide korrigierten Diagramme. Beide verwenden die Komposition zwischen Sprechstunde und Zeitfenster und enthalten keine künstlichen Schlüssel oder erfundenen Elemente.

### Meine Regeln für Datenmodelle

- Verwende ausschließlich die in der Beschreibung genannten Klassen, Attribute und Assoziationen.
- Gib jedes Attribut mit dem passenden fachlichen Datentyp an, zum Beispiel `Kennung`, `Name`, `Datum`, `Uhrzeit`, `Ort` oder `Zeitpunkt`.
- Verwende keine künstlichen Schlüssel und keine technischen Datentypen.
- Nimm keine Operationen in das Datenmodell auf.
- Gib bei jeder Assoziation die aus der Beschreibung abgeleiteten Multiplizitäten an beiden Enden an. Ein Sekretariat betreut mindestens eine Lehrperson; eine Lehrperson wird von höchstens einem Sekretariat betreut.
- Stelle die Beziehung zwischen Sprechstunde und Zeitfenster als Komposition dar, weil das Zeitfenster mit der Sprechstunde gelöscht wird.

## Aufgabe 4 — Zustandsdiagramm

| Abweichung laut Agent | Urteil | Begründung |
|---|---|---|
| Absagen ist auch im Zustand „verfallen“ möglich. | Nicht berechtigt | Im gespeicherten Diagramm führen nur `frei`, `gebucht` und `gesperrt` nach `abgesagt`; aus `verfallen` gibt es keinen Übergang. Das entspricht der Beschreibung. |

## Ein System, vier Sichten

### Was kommt mehrfach vor?

| Element | Use-Case | Aktivität | Klassen | Zustand |
|---|---|---|---|---|
| Studierende | Akteur „Studierende“ | Bahn „Studentin“ | Klasse `Studierende` | — |
| Lehrperson | Akteur „Lehrende“ | Aktion „Lehrperson benachrichtigen“ | Klasse `Lehrperson` | — |
| Sprechstunde | „Sprechstunde anlegen/absagen“ | Sprechstunde auswählen | Klasse `Sprechstunde` | — |
| Zeitfenster | freies Zeitfenster buchen | anzeigen, auswählen und als gebucht vermerken | Klasse `Zeitfenster` | Oberzustand `angeboten`, Unterzustände `frei`, `gebucht`, `gesperrt` usw. |
| Buchung | buchen, stornieren, iCal herunterladen | Buchung eintragen und bestätigen | Klasse `Buchung` | Zustand `gebucht` bildet die Belegung ab |
| Warteliste | „Auf Warteliste setzen“ | anbieten und Studentin eintragen | — | — |

### Wo passt es nicht zusammen?

- Die Warteliste kommt in Use-Case- und Aktivitätsdiagramm vor, aber nicht im Datenmodell; Beschreibung 3 nennt dafür keine Klasse oder Attribute.
- Der Anmeldedienst ist ein Akteur im Use-Case-Diagramm. Im Aktivitätsdiagramm erscheint nur die Anmeldung der Studentin; der externe Dienst, der sie prüft, ist dort nicht dargestellt.
- Das Zustandsdiagramm modelliert die Lebensdauer des Zeitfensters; die Buchung und ihre Benachrichtigungen aus dem Aktivitätsdiagramm sind dort keine eigenen Aktionen. Die Diagramme widersprechen sich dabei nicht, sondern zeigen unterschiedliche Sichten.

### Aus „Zeitfenster“ wird „Termin“

**Stellen:** 15 Vorkommen in 4 Diagrammdateien (`usecase.puml`, `aktivitaet.puml`, `klassen.md` und `klassen-regeln.md`); das Zustandsdiagramm enthält den Begriff nicht. Die Fotos bleiben unverändert.
