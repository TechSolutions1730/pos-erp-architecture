# Offline first

A shop that cannot take a sale because the internet dropped has a design problem, not a network problem.

## The rule

Every sale is saved on the shop computer first. Syncing to the cloud is a background job that can fail and retry without anyone at the till noticing.

```mermaid
flowchart LR
    T[Till] --> L[(Local database on shop PC)]
    L --> Q[Sync queue]
    Q -- internet up --> C[(Cloud database)]
    Q -- internet down --> W[Wait and retry]
    W --> Q
```

## Design decisions

- **Local database:** a file-based database such as SQLite is enough for one shop and has no server to keep alive.
- **Sync queue:** each change is a row in a queue with a status. Retry with a growing delay.
- **IDs:** generate IDs on the shop PC (not by the cloud) so two shops never clash.
- **Conflicts:** decide per data type. Sales are append-only, so they never conflict. Prices and menus flow one way, from head office to shop.
- **Backups:** a nightly copy of the local file to somewhere else. Offline does not mean unprotected.
- **When to skip it:** a restaurant with reliable internet and a cloud POS can run cloud-only. Offline first matters most for retail shops and branches with unstable connections.
