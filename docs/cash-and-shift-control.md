# Cash and shift control

Most till losses are not dramatic. They are small gaps nobody can trace. Shift control makes each gap traceable to a person and a time.

## Flow

```mermaid
flowchart TD
    A[Cashier opens shift with counted float] --> B[Sales, refunds, cash in and out recorded against the shift]
    B --> C[Cashier closes shift and counts the drawer]
    C --> D{Counted cash equals expected cash?}
    D -- yes --> E[Shift closed]
    D -- no --> F[Variance recorded with reason]
    F --> G[Manager reviews and signs off]
    G --> E
```

## Rules we build in

1. **One open shift per drawer.** No sales without an open shift.
2. **Expected cash is calculated, not typed:** opening float + cash sales - cash refunds + cash in - cash out.
3. **Variance is recorded, never hidden.** The system stores the gap even when it is zero.
4. **Overrides need a role.** Voids, discounts over a limit and refunds require manager approval, and each is logged with who approved.
5. **Reports show variance by cashier and by day,** so patterns are visible without accusing anyone over a single bad night.

## Roles at a glance

| Role | Typical rights |
| --- | --- |
| Cashier | Sell, take payment, open and close own shift |
| Kitchen | See and update tickets only |
| Manager | Approve voids and discounts, review variance, edit menu |
| Owner | Everything, plus reports across branches |
