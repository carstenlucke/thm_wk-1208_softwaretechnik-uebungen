# Von Hand und mit dem Agenten — Terminplaner für die THM


## Aufgabe 1 — Use-Case-Diagramm

1. 
-In meinem Diagramm gibt es den Use-Case „iCal-Datei herunterladen“. Im Diagramm des Agenten heißt dieser „Buchung als iCal-Datei herunterladen“. Die Variante des Agenten ist genauer, da sie verdeutlicht, dass es um eine konkrete Buchung geht.

-Der Agent hat den Use-Case „Mit Hochschulkonto anmelden“ ergänzt. Dieser kommt in meinem Diagramm nicht vor.

-In meinem Diagramm gibt es den Use-Case „Anmeldung prüfen“, während der Agent diesen nicht als eigenständigen Use-Case dargestellt hat.

-Der Agent hat zusätzlich die Benachrichtigungen berücksichtigt. Beispielsweise werden Lehrende und Personen, die einen Termin gebucht haben, benachrichtigt.

-In meinem Diagramm gibt es den Akteur „Anmeldedienst“. Dieser ist beim Agenten genauer als „Anmeldedienst des Rechenzentrums“ bezeichnet.

2. Use-Case oder Schritt?

Ein Unterschied besteht darin, wie die Funktionen dargestellt werden.

In meinem Diagramm gibt es beispielsweise den Use-Case „Auf Warteliste setzen“ und „Anmeldung prüfen“. Diese beschreiben eigenständige Funktionen, die für den Benutzer ein Ergebnis haben.

Der Agent hat dagegen einige zusätzliche Informationen als Notizen dargestellt. Dazu gehören beispielsweise die Aufteilung der Sprechstunde in Zeitfenster von jeweils 15 Minuten und die Benachrichtigung der beteiligten Personen.

Das ist sinnvoll, da solche Informationen eher den Ablauf oder zusätzliche Bedingungen beschreiben und nicht unbedingt eigenständige Use-Cases darstellen.

3. «include» und «extend»

Bei meinem Diagramm und dem Diagramm des Agenten gibt es Unterschiede bei der Verwendung von «include» und «extend».

In meinem Diagramm werden beispielsweise das Anlegen und Absagen einer Sprechstunde mit «include» mit der Anmeldung verbunden. Auch das Stornieren eines Termins beinhaltet die Prüfung der Anmeldung.

Der Agent verwendet «include» ebenfalls für die Anmeldung mit dem Hochschulkonto. Dadurch wird deutlich, dass die Anmeldung eine notwendige Voraussetzung für bestimmte Funktionen ist.

Beim «extend» gibt es ebenfalls einen Unterschied: In meinem Diagramm erweitert „Auf Warteliste setzen“ das Buchen eines Termins. Der Agent hat dagegen „Auf Warteliste setzen“ als Erweiterung des Buchens eines Zeitfensters dargestellt. Außerdem hat er den Erweiterungspunkt „Sprechstunde ausgebucht“ angegeben.

Die Pfeilrichtung ist bei der Darstellung von «extend» wichtig: Sie muss vom erweiternden Use-Case zum erweiterten Use-Case zeigen.

4. Der Anmeldedienst

In meinem Diagramm ist der Anmeldedienst als eigenständiger Akteur außerhalb des Systems dargestellt. Der Agent hat ihn ebenfalls als Akteur eingezeichnet, aber genauer als „Anmeldedienst des Rechenzentrums“ bezeichnet.

Das ist grundsätzlich sinnvoll, da der Anmeldedienst ein externes System ist, mit dem der Terminplaner kommuniziert. Er sollte deshalb nicht innerhalb des Systemrahmens als normaler Use-Case dargestellt werden



**Meine Korrektur in `usecase.puml`:** …

@startuml usecase
left to right direction
skinparam packageStyle rectangle

actor "Lehrende" as L
actor "Studierende" as S
actor "Sekretariat" as Sek
actor "Anmeldedienst\ndes Rechenzentrums" as AD <<System>>

rectangle "Terminplaner" {
  usecase "Sprechstunde anlegen" as UC_Anlegen
  usecase "Sprechstunde absagen" as UC_Absagen
  usecase "Termin buchen\n--\nextension points:\nSprechstunde ausgebucht" as UC_Buchen
  usecase "Auf Warteliste setzen" as UC_Warteliste
  usecase "Buchung stornieren" as UC_Stornieren
  usecase "Buchung als iCal-Datei\nherunterladen" as UC_iCal
  usecase "Mit Hochschulkonto anmelden" as UC_Anmelden
}

L   -- UC_Anlegen
L   -- UC_Absagen
Sek -- UC_Anlegen
S   -- UC_Buchen
S   -- UC_Stornieren
S   -- UC_iCal

UC_Anlegen    ..> UC_Anmelden : <<include>>
UC_Absagen    ..> UC_Anmelden : <<include>>
UC_Buchen     ..> UC_Anmelden : <<include>>
UC_Stornieren ..> UC_Anmelden : <<include>>
UC_Warteliste ..> UC_Buchen   : <<extend>>

UC_Anmelden -- AD

note right of UC_Anlegen
  Der Terminplaner teilt die Sprechstunde
  in Zeitfenster zu 15 Minuten.
  Das Sekretariat legt nur für die
  Lehrenden an, die es betreut.
end note

note right of UC_Absagen
  Benachrichtigt alle, die ein
  Zeitfenster gebucht haben.
end note

note right of UC_Stornieren
  Benachrichtigt die Lehrperson.
end note

note bottom of UC_Warteliste
  Bedingung: Sprechstunde ausgebucht
end note

@enduml


- Ich habe lediglich "Zeitfenster buchen" in "Termin buchen" geändert, da es besser zur Aufagbenstellung passt, es verändert sonst aber nichts 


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
