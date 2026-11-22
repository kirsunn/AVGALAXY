# ArchiMate — контекст AVGALAXY (v0.8)

Канон детализации — VIP `architecture/`. Здесь витрина.

```mermaid
flowchart TB
  subgraph business [Business]
    Sponsor[Sponsor]
    Human[Human_decision]
    GAP[Architect_GAP]
    Expert[Expert_IDS]
  end
  subgraph app [Application_AVGALAXY]
    CONN[ALX_CONN]
    HUB[ALX_HUB]
    BUILD[ALX_BUILD]
    BASE[ALX_BASE]
    CALC[ALX_CALC]
    TZ[ALX_TZ]
    VAR[ALX_VAR]
    IDS[ALX_IDS]
  end
  GAP --> CONN
  Expert --> IDS
  CONN --> HUB
  BUILD --> TZ
  TZ --> VAR
  TZ --> IDS
  BASE --> IDS
  HUB --> BASE
  HUB --> CALC
  IDS --> Human
  BASE --> Human
  Human --> Sponsor
```

Линейка: BUILD → BASE → CALC → HUB → CONN · TZ/VAR/IDS по запросу.
