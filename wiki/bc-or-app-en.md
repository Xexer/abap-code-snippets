```mermaid
flowchart TD
    Q1{"1. Custom UX, complex processes,<br/>or dedicated Launchpad tile needed?<br/>(FPM, charts, custom sections, transactional data)"}

    Q1 -->|Yes| R1["Custom RAP Application<br/>────────────────────<br/>• Full UX & FPM freedom<br/>• Instance-based locking & draft<br/>• Dedicated UI deployment & tile"]
    Q1 -->|No| Q2{"2. More than ~10,000 entries or<br/>frequent concurrent editing?"}

    Q2 -->|Yes| R2["Hybrid: SMBC without Singleton<br/>────────────────────<br/>• No dedicated UI deployment<br/>• Instance-based locking<br/>• Full List Report filter bar<br/>• Manual SMBC setup"]
    Q2 -->|No| Q3{"3. Full List Report filter bar required?<br/>(Is @Search.searchable not enough?)"}

    Q3 -->|Yes| R2
    Q3 -->|No| R3["Standard Business Configuration<br/>────────────────────<br/>• ADT wizard with Singleton pattern<br/>• Inline editing & Upload app<br/>• Locks entire table on edit"]

    R2 --> Q4{"4. Do changes require transport?<br/>(Delivery Class C)"}
    R3 --> Q4

    Q4 -->|Yes| T1["Transport: Automatic<br/>TOBJ/SOBJ & SelectCustomizingTransptReq"]
    Q4 -->|No| T2["Transport: No Transport<br/>Delivery Class A – Maintained per client"]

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