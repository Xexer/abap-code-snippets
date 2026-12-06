```mermaid
flowchart TD
    Q1{"1. Individuelle UX, komplexe Prozesse<br/>oder eigene Launchpad-Kachel nötig?<br/>(FPM, Charts, Custom Sections, Bewegungsdaten)"}

    Q1 -->|Ja| R1["Eigene RAP-Anwendung<br/>────────────────────<br/>• Volle UX- & FPM-Freiheit<br/>• Instanzbasiertes Sperren & Draft<br/>• Eigenes UI-Deployment & Kachel"]
    Q1 -->|Nein| Q2{"2. Über ca. 10.000 Einträge oder<br/>häufige parallele Pflege?"}

    Q2 -->|Ja| R2["Hybrid: SMBC ohne Singleton<br/>────────────────────<br/>• Kein eigenes UI-Deployment<br/>• Instanzbasiertes Sperren<br/>• Volle List-Report-Filterbar<br/>• Manuelle SMBC-Einrichtung"]
    Q2 -->|Nein| Q3{"3. Vollwertige List-Report-Filterbar nötig?<br/>(Reicht @Search.searchable nicht aus?)"}

    Q3 -->|Ja| R2
    Q3 -->|Nein| R3["Standard Business Configuration<br/>────────────────────<br/>• ADT-Wizard mit Singleton-Pattern<br/>• Inline-Editing & Upload-App<br/>• Sperrt gesamte Tabelle bei Edit"]

    R2 --> Q4{"4. Änderungen transportpflichtig?<br/>(Auslieferungsklasse C)"}
    R3 --> Q4

    Q4 -->|Ja| T1["Transport: Automatic<br/>TOBJ/SOBJ & SelectCustomizingTransptReq"]
    Q4 -->|Nein| T2["Transport: No Transport<br/>Auslieferungsklasse A – Pflege im Mandanten"]

    classDef question fill:#e8f1fb,stroke:#2b6cb0,stroke-width:2px,color:#1a202c
    classDef rap fill:#fef3c7,stroke:#d97706,stroke-width:2px,color:#1a202c
    classDef hybrid fill:#e0e7ff,stroke:#4f46e5,stroke-width:2px,color:#1a202c
    classDef bc fill:#dcfce7,stroke:#16a34a,stroke-width:2px,color:#1a202c
    classDef transport fill:#f3f4f6,stroke:#6b7280,stroke-width:1.5px,stroke-dasharray:5 5,color:#1a202c

    class Q1,Q2,Q3,Q4 question
    class R1 rap
    class R2 hybrid
    class R3 bc
    class T1,T2 transport
```