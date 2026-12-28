# Von Hand und mit dem Agenten — Terminplaner für die THM

## Aufgabe 1 — Use-Case-Diagramm
In meiner Skizze hatte ich ein Use Case mit der Bezeichnung "15min Zeitfenster" und im Agenten Diagramm fehlt dies bzw taucht nicht als eigener Use Case auf. Dafür gibt es im Agenten Diagramm einen zusätzlichen Use Case mit "Anmeldung prüfen".
Anmeldedienst ist ein Akteuer.
In meiner Skizze habe ich keine Pfeile, aber im Agenten Diagramm gibt es Pfeile bis auf Anmeldedienst

- 

**Meine Korrektur in `usecase.puml`:** …
Ich hab die gerichtete Assoziation von Anmeldung mit Hochschulkonto zu Anmeldung prüfen zu einer binäre Assoziation geändert, weil bei einer gerichtete Assoziation kann Anmeldung prüfen das Ergebnis der Prüfung nicht zurück an Anmeldung mit Hochschukkonto schicken. Jetzt kann eine korrekte Anmeldung zurück gemeldet werden.

## Aufgabe 2 — Aktivitätsdiagramm
In meiner Skizze wird die Verzweigung "Angemeldet" nicht wieder zusammengeführt, sprich der "Nein" Pfad endet somit beim "Hochschulkonto" in die Sackgasse. Die letzten drei Schritte nutzen den falschen Kreis und laufen dirket ins Ziel, stattdessen müsste man einen schwarzen Balken vorne und hinter verwenden, sodass die drei Schritte gleichzeitig passieren können.

**Die Änderung um die Warteliste:** …
Der Agent hat nur das eingetragen was verlangt wurde. Die Verzweigung ist korrekt 

## Aufgabe 3 — Klassendiagramm


| Verstoß | ohne Regeln | mit Regeln |
|---|---|---|
| künstliche Schlüssel | 0 | 0 |
| technische statt fachlicher Datentypen | 0 | 0 |
| Erfundenes (Attribute, Klassen, Operationen) | 2 | 2|
| fehlende oder abweichende Multiplizitäten | 0 | 0 |
| Assoziation statt Komposition |0| 0 |

**Was die Regeln behoben haben und was nicht:** Er hat Klassen erfunden 

### Meine Regeln für Datenmodelle
 - Nutze Attribute, die nur im Text stehen und erfinde keine künstliche IDs
 - Verwende für alle Attribute passende Datentypen
 - Schreib die genaue Muliplizität am Ende jeder Verbindungslinie
 - Zeichne nur Klassen und Verbindungen , die wieklich in der Beschreibung genannt wurden 


## Aufgabe 4 — Zustandsdiagramm

| Abweichung laut Agent | Urteil | Begründung |
|---|---|---|
| 1. Falsches Subjekt (Sprechstunde statt Zeitfenster) | Berechtigt | Der Text beschreibt die Zustände eines Zeitfensters, nicht der Sprechstunde. |
| 2. Startzustand ist nicht frei | Berechtigt | Ein Zeitfenster ist nach dem Anlegen sofort frei. |
| 3. anlegen ist kein Zustand | Berechtigt | Anlegen ist nur ein Start-Ereignis und kein eigener Zustand. |
| 4. Zustand abgesagt fehlt | Berechtigt | Bei einer Absage wechselt das Zeitfenster in diesen Zustand. |
| 5. Zustand verfallen fehlt | Berechtigt | Ungebuchte Zeitfenster verfallen bei Beginn. |
| 6. Übergänge nach abgesagt fehlen | Berechtigt | Jedes offene Zeitfenster kann jederzeit abgesagt werden. |
| 7. Übergang frei --> verfallen fehlt | Berechtigt | Ein freies Zeitfenster verfällt laut Text bei Beginn. |
| 8. Übergang gesperrt --> verfallen fehlt | Berechtigt | Auch ein gesperrtes Zeitfenster verfällt bei Beginn. |
| 9. gebucht --> wahrgenommen ohne Zeitauslöser | Berechtigt | Ohne Zeitauslöser schaltet der Übergang sofort statt erst bei Beginn. |
| 10. Guard ist keine boolesche Bedingung | Berechtigt | Eine Bedingung muss wahr oder falsch sein, keine reine Zeitspanne. |
| 11. Finalzustand widerspricht Beschreibung | Teilweise berechtigt | Ein Finalzustand löscht das Objekt, es bleibt aber nur unverändert. |
| 12. Übergang Sprechstunde --> [*] unerreichbar | Berechtigt | Ohne inneren Endzustand löst dieser Übergang nach UML-Regeln nie aus. |




## Ein System, vier Sichten


### Was kommt mehrfach vor?

| Element | Use-Case | Aktivität | Klassen | Zustand |
|---|---|---|---|---|
### Was kommt mehrfach vor?

| Element | Use-Case-Diagramm | Aktivitätsdiagramm | Klassendiagramm | Zustandsdiagramm |
| :--- | :--- | :--- | :--- | :--- |
| **Zeitfenster** | Teil von Use-Cases (15 min Zeitfenster, freies Zeitfenster buchen) | Aktionen & Bedingung (freies Zeitfenster der Sprechstunde, Zeitfenster wählen & Anliegen schreiben, Zeitfenster frei?, Zeitfenster als gebucht markieren) | Klasse Zeitfenster (ohne eigene Attribute) | Subjekt der gesamten Zustandsmaschine (im Diagramm selbst nicht namentlich genannt) |
| **Sprechstunde** | Use-Case (Sprechstunde, Sprechstunde anlegen, Sprechstunde absagen) | Aktion (Sprechstunde) | Klasse Sprechstunde (mit Datum, Beginn, Ende, Ort) | – |
| **Lehrende / Lehrperson** | Akteur Lehrende & Use-Case Lehrperson Benachrichtigung | Aktion Lehrperson | Klasse Lehrende (erbt von Person) | – |
| **Studierende** | Akteur Studierende & Use-Case Studierende Benachrichtigung | – (nur indirekt über Hochschulkonto) | Klasse Studierende (erbt von Person) & Attribut Student/in in Buchung | – |
| **Buchung** | Teil von Use-Case (Buchung stornieren, freies Zeitfenster buchen) | Aktion (Buchung eingetragen) | Klasse Buchung (mit Student/in, Zeitpunkt buchung, Anliegen) | Übergang buchen (in Zustand Gebucht) |
| **Anmeldung / Hochschulkonto** | Akteur Anmeldedienst & Use-Case Anmeldung | Bedingung Angemeldet & Aktion Hochschulkonto | Attribut Hochschulkonto in der Klasse Person | – |
| **iCal-Datei** | Use-Case iCal-Datei herunterladen | Aktion Bestätigung mit iCal-Datei | – | – |
| **Sekretariat** | Akteur Sekretariat | – | Klasse Sekretariat (mit Bezeichnung, Raum) | – |

### Wo passt es nicht zusammen?

- Der Klasse Zeitfenster fehlt im Klassendiagramm, ein Attribut für die Zustände aus dem Zustandsdiagramm.
- Die Begriffe für Lehrende und Studierende wechseln zwischen den Diagrammen (Lehrperson, Student/in).
- Der Use-Case freies Zeitfenster buchen ist im Aktivitätsdiagramm in mehrere Schritte aufgeteilt.
- Der Anmeldedienst aus dem Use-Case-Diagramm wird im Aktivitätsdiagramm nur als Angemeldet oder Hochschulkonto genannt.
- Die Warteliste fehlt im Klassen- und Aktivitätsdiagramm, das Sekretariat hat keinen eigenen Ablauf.

### Aus „Zeitfenster“ wird „Termin“

**Stellen:** 7 in 3 Dateien
