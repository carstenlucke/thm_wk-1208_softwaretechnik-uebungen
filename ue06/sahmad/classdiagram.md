```mermaid
classDiagram
    %% Klassen
    class Person : +hochschulkonto +kennung +name
    class Lehrperson : +titel
    class Student : +studiengang
    class Sprechstunde : +datum +beginn +ende +ort
    class Zeitfenster
    class Buchung : +buchungszeitpunkt +anliegen
    class Sekretariat : +bezeichnung +raum
    
    %% Vererbung
    Person <|-- Lehrperson
    Person <|-- Student
    
    %% 1. Lehrperson "1" bietet Sprechstunde "0..*" an.
    %%    Jede Sprechstunde gehört genau "1" Lehrperson.
    Lehrperson *-- Sprechstunde : 1/0..*
    Sprechstunde --|{1} Lehrperson
    
    %% 2. Sprechstunde "1" besteht aus "1..*" Zeitfenstern.
    %%    Komposition: Zeitfenster mit der Sprechstunde gelöscht.
    Sprechstunde o--|1..* Zeitfenster
    Zeitfenster --|{1} Sprechstunde
    
    %% 3. Zeitfenster "1" hat "0..1" Buchung.
    %%    Jede Buchung gehört genau "1" Zeitfenster.
    Zeitfenster --|{0..1} Buchung
    Buchung --|{1} Zeitfenster
    
    %% 4. Jede Buchung gehört genau "1" Student.
    Buchung --|{1} Student
    
    %% 5. Sekretariat "1" betreut "1..*" Lehrpersonen.
    %%    Jede Lehrperson wird von "0..1" Sekretariat betreut.
    %%    KEINE Komposition.
    Sekretariat *-- Lehrperson : 1..*
    Lehrperson --|{0..1} Sekretariat
```