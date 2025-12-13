``` mermaid
flowchart TD
    subgraph A. Autoryzacja i Wejście
        Start["Start Systemu"] --> L{Logowanie i Autoryzacja?};
        L -- Tak --> R{Sprawdzenie Roli?};
        L -- Nie --> Error["Błąd Logowania"];
    end

    subgraph B. Działania na Zadaniach
        direction LR
        subgraph Proces Zadań
            R -- Rola: Student --> VS("Przegląd Zadań");
            R -- Rola: Instruktor --> CT("Tworzenie zadania");
            R -- Rola: Administrator --> RM("Zarządzanie Rolami");

            CT --> AT("Przypisywanie zadań");
            AT --> VS;
            VS --> US("Aktualizacja Statusu");
        end
    end

    subgraph C. Procesy Wspierające
        US --> NOTIF["Powiadomienia Wysyłanie"];
        VS --> NOTIF;
        NOTIF --> ODB["Odbiór Powiadomień"];

        RM --> R;
        R --> REP("Raporty i Eksport");
    end

    subgraph D. Testy i Koniec
        REP --> E["Koniec Sesji"];
        TU(["Testy Jednostkowe CI"])
    end

    %% Połączenia między procesami
    ODB --> VS;
    US --> E;

    %% Procesy poza głównym przepływem
    style TU fill:#f9f,stroke:#333,stroke-width:2px
