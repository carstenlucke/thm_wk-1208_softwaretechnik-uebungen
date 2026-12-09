# Use-Case-Diagramm – Terminplaner

```mermaid
  graph LR
  Lehrende([Lehrende])
  Studierende([Studierende])
  Sekretariat([Sekretariat])
  Anmeldedienst([Anmeldedienst des Rechenzentrums])

  subgraph Terminplaner
    Anlegen((Sprechstunde anlegen))
    Aufteilen((In 15-Minuten-Zeitfenster aufteilen))
    Buchen((Freies Zeitfenster buchen))
    Warteliste((Auf Warteliste setzen))
    Stornieren((Buchung stornieren))
    BenachrichtigenLP((Lehrperson benachrichtigen))
    Absagen((Sprechstunde absagen))
    BenachrichtigenStud((Gebuchte Studierende benachrichtigen))
    ICal((Buchung als iCal-Datei herunterladen))
    Anmelden((Mit Hochschulkonto anmelden))
  end

  Lehrende --- Anlegen
  Lehrende --- Absagen
  Lehrende --- BenachrichtigenLP
  Studierende --- Buchen
  Studierende --- Warteliste
  Studierende --- Stornieren
  Studierende --- ICal
  Sekretariat --- Anlegen
  Anmeldedienst --- Anmelden

  Anlegen -->|include| Aufteilen
  Anlegen -->|include| Anmelden
  Buchen -->|include| Anmelden
  Stornieren -->|include| Anmelden
  Absagen -->|include| Anmelden
  Warteliste -.->|extend: ausgebucht| Buchen
  Stornieren -->|include| BenachrichtigenLP
  Absagen -->|include| BenachrichtigenStud
```

Das Sekretariat legt Sprechstunden für die Lehrenden an, die es betreut.
