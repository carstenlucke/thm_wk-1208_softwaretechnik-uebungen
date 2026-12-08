# Stakeholder und Systemkontext — Terminplaner für die THM

<!-- Aufgabe 1 des Übungsblatts. Ersetzen Sie die Platzhalter … und fügen
     Sie so viele Zeilen hinzu, wie Sie benötigen. Löschen Sie die
     Kommentare, sobald Sie fertig sind. -->

## Stakeholder

| Stakeholder | Worauf hat er Einfluss? |
|---|---|
| Studierende | Sie entscheiden durch ihre Nutzung, ob das System angenommen wird, und bringen Anforderungen an eine einfache Buchung ein. |
| Lehrende | Sie bestimmen, welche Sprechstunden und Prüfungstermine angeboten werden und welche Angaben ein Termin braucht. |
| Sekretariate | Sie legen fest, welche Übersichten und Auswertungen, z.B. zu Absagen, das System liefern muss. |
| Hochschulleitung (Auftraggeber) | Sie entscheidet über Auftrag, Budget und Einführungstermin und damit über den Umfang des Projekts. |
| Entwicklerteam der Hochschule | Es bestimmt anhand der Spezifikation Architektur, Technik und Umsetzung des Systems. |
| Rechenzentrum der THM | Es legt fest, unter welchen technischen Bedingungen das System betrieben wird, und stellt das Hochschulkonto bereit. |


## Systemkontext

<!-- Mindestens fünf Aspekte. Art: Person, System im Betrieb, Prozess,
     Ereignis oder Dokument. -->

| Aspekt | Art | Warum gehört er zum Kontext? |
|---|---|---|
| Studierende | Person | Sie buchen und sagen Termine ab und bestimmen damit, wie einfach die Buchung sein muss. |
| Lehrende | Person | Sie bieten Sprechstunden und Prüfungstermine an und legen fest, welche Angaben ein Termin hat. |
| Hochschulkonto | System im Betrieb | Über das Hochschulkonto melden sich alle Nutzer an; der Terminplaner muss sich daran anbinden. |
| Kalender der Beteiligten | System im Betrieb | Termine sollen als iCal-Datei exportiert und später vielleicht direkt eingetragen werden. |
| KI-Agenten | System im Betrieb | Sie steuern den Terminplaner über die API und dürfen nur bestimmte Vorgänge auslösen. |

## Irrelevante Umgebung

- **Bibliothekssystem der THM**: Es verwaltet die Ausleihe von Büchern und Medien. Mit Sprechstunden und Prüfungsterminen hat es nichts zu tun, und der Terminplaner tauscht keine Daten damit aus.
- **Speiseplan und Bezahlsystem der Mensa**: Sie betreffen die Verpflegung auf dem Campus. Für das Anbieten, Buchen und Absagen von Terminen spielen sie keine Rolle.