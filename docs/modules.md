# Modules

## Restaurant POS

| Module | What it does | Watch out for |
| --- | --- | --- |
| Till (front of house) | Takes orders, applies discounts, takes payment | Fast item search, split bills, held orders |
| Kitchen display | Shows tickets by station, marks them ready | Re-fires and modified orders need to stand out |
| Table and QR ordering | Guests order from their phone, staff approve | Approval step stops fake or mistaken orders |
| Cash and shifts | Opens and closes drawers, records variance | See [cash-and-shift-control](cash-and-shift-control.md) |
| Inventory and recipes | Deducts ingredients per sale, tracks stock | Recipe accuracy decides stock accuracy |
| Reports | Daily sales, item mix, profit and loss | Cost of goods only works with recipes |
| Users and roles | Controls who can void, discount, refund | Log every override |

## Retail shop ERP

| Module | What it does | Watch out for |
| --- | --- | --- |
| Sales and invoicing | Counter sales, pre-orders, customer credit | Credit balances need a clear ledger |
| Inventory | Stock by item, reorder levels | Items made of parts (bundles, bouquets) need recipes too |
| Pricing | Selling price, minimum floor price | A floor price stops accidental loss-making discounts |
| Wastage | Records spoiled or damaged stock | Without it, stock never reconciles |
| Purchasing | Supplier orders and receipts | Match receipts to orders |
| Accounts | Daily cash, expenses, profit | Export to the accountant's format |

## Workforce ERP (guarding and field staff)

| Module | What it does | Watch out for |
| --- | --- | --- |
| Check-ins | Staff confirm location from a phone, with a PIN | GPS alone is easy to fake, so add a second factor |
| Licence tracking | Watchlist for expiring licences and certificates | Alert early enough to renew |
| Rota and payroll | Hours to pay, with rules per client | Keep pay rules and client charge rules separate |
| Client billing | Charge rates and invoices per site | Rates change per contract |
| Permissions | Role-based access | Managers see their sites only |
