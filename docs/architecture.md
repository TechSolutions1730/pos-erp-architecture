# Architecture

Two deployment shapes cover most of our POS and ERP work.

## 1. Cloud edition (restaurants with reliable internet)

```mermaid
flowchart LR
    subgraph Branch
        T[Tills] 
        K[Kitchen displays]
        Q[Guest QR ordering]
    end
    T --> API[Web application]
    K --> API
    Q --> API
    API --> DB[(PostgreSQL)]
    API --> R[Reports and inventory]
    O[Owner dashboard] --> API
```

- One web application serves every branch.
- Guest QR orders land in a staff approval queue before they reach the kitchen.
- Reports and stock are read from the same database as sales.

## 2. Offline shop edition (retail shops, unstable connections)

```mermaid
flowchart LR
    T[Shop PC: till and back office] --> L[(SQLite file)]
    L --> S[Sync service]
    S -.-> C[(Head office / cloud)]
    L --> B[Nightly backup]
```

- Everything the shop needs runs on one PC.
- The sync service sends sales upward and pulls price and product updates down when the internet is available.

## Which one?

| Question | Cloud | Offline shop |
| --- | --- | --- |
| Internet reliable at every till? | Yes | No |
| Several branches, one owner view? | Natural fit | Needs the sync service |
| One small shop, simple needs? | More than needed | Good fit |
| Hardware | Any browser device | A shop PC |
