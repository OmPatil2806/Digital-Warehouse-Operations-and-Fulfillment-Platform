# Features in detail

How each part of the warehouse works: logins and roles, master data and the warehouse
layout, inventory, orders and fulfillment, purchasing, and dashboards. Step-by-step use
per role is in the [user guide](user-guide.md); every endpoint is listed in [api.md](api.md).

## Authentication & Roles

### How login works

- **Access token**: a short-lived JWT (30 min) returned by `POST /auth/login`. The frontend keeps it **in memory only** and sends it as `Authorization: Bearer <token>`.
- **Refresh token**: a long-lived random token (7 days) set as an **httpOnly, SameSite=Lax cookie** that JavaScript cannot read. Only its SHA-256 hash is stored in the database.
- **Rotation**: every refresh replaces the refresh token. If an old, already-used refresh token is presented again (a sign of theft), **all sessions of that user are revoked**.
- The frontend refreshes automatically on a `401` (one shared refresh for parallel requests) and restores the session after a page reload.
- Passwords are hashed with **bcrypt** (via `pwdlib`). Policy: 8+ characters, max 72 bytes, at least one letter and one digit.
- Outside `development`/`test`, the API refuses to start with the default `SECRET_KEY`.
- **Failed logins**: 5 wrong passwords within 15 minutes lock the account for 15 minutes (HTTP 429; the login page says when to try again).
- Every API response carries security headers, CORS allows only the web app's origin, and unexpected errors return a plain message with a reference instead of technical details. The full security review is in [docs/security.md](security.md).

### Auth endpoints (`/api/v1/auth`)

| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/auth/login` | Email + password → access token; sets the refresh cookie |
| `POST` | `/auth/refresh` | New access token from the refresh cookie (rotates the cookie) |
| `POST` | `/auth/logout` | Revokes the current session and clears the cookie |
| `GET` | `/auth/me` | The logged-in user |

### User management (`/api/v1/users`, admin only)

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/users?q=&role=&is_active=&offset=0&limit=50` | Paginated user list; search name/email, filter by role and status |
| `POST` | `/users` | Create a user (default role: customer) |
| `GET` | `/users/{id}` | Get a user |
| `PATCH` | `/users/{id}` | Partial update (email, name, password, roles, active). A password change ends all the user's sessions |
| `POST` | `/users/{id}/deactivate` | Block login and end all sessions immediately |

Safety rules: an admin cannot deactivate themselves or remove their own admin role, and the last active admin can never be removed.

In the web app, administrators manage accounts on the **Users** page (create, edit roles, reset password, deactivate / reactivate).

### Roles

| Role | Responsibilities | Sees in the app |
|------|------------------|-----------------|
| **Admin** | Users, audit, everything else | Every page, plus Users and Audit log (admins pass every role check) |
| **Manager** | Master data, approvals, purchasing, KPIs, ML decisions | Dashboard, Products, Suppliers, Warehouse layout, Inventory, Purchase orders, Orders, Fulfillment, Shipments, Alerts, Reports, ML insights |
| **Staff** | Receiving, picking, packing, shipping, counting | The manager's pages except Suppliers; reads master data, stock losses wait for a manager |
| **Customer** | Placing and tracking their own orders | Dashboard, My orders, Shipments and returns (their own) |

Step by step for each role: [docs/user-guide.md](user-guide.md).

The backend enforces roles with `require_roles(...)` on each endpoint; the frontend hides navigation and guards routes with `<ProtectedRoute roles={[...]}>`.


## Master Data & Warehouse Layout

### Catalog endpoints

| Area | Endpoints |
|------|-----------|
| Categories | `GET /categories` · `GET /categories/{id}` · `POST /categories` · `PATCH /categories/{id}` |
| Products | `GET /products?q=&category_id=&supplier_id=&is_active=&sort=&offset=&limit=` · `GET /products/{id}` · `POST /products` · `PATCH /products/{id}` · `GET /products/{id}/suppliers` |
| Suppliers | `GET /suppliers?q=&is_active=&sort=` · `GET /suppliers/{id}` · `POST /suppliers` · `PATCH /suppliers/{id}` |
| Supplier offers | `GET /suppliers/{id}/products` · `POST /suppliers/{id}/products` · `PATCH` / `DELETE /suppliers/{id}/products/{product_id}` |

- **Search** covers SKU, name, brand and barcode; the **category filter includes sub-categories**; sorting: `sku`, `name`, `unit_price`, `created_at` (prefix `-` for descending).
- **Exact decimals**: money and measurements are stored as integers of the smallest unit (cents, grams, millimetres) and returned as strings, e.g. `"899.99"`.
- **Nothing is deleted**: records are archived with `PATCH {"is_active": false}` and restored with `true`.
- SKUs and supplier codes are unique (stored in upper case); duplicates return `409`, missing or archived references `422`.
- A product has at most one **preferred supplier**.

### Warehouse layout endpoints

| Area | Endpoints |
|------|-----------|
| Warehouses | `GET /warehouses` · `POST /warehouses` · `GET` / `PATCH /warehouses/{id}` · `GET /warehouses/{id}/layout` (full tree with capacity totals) |
| Zones | `POST /warehouses/{id}/zones` · `PATCH /zones/{id}` · `POST /zones/{id}/generate` (bulk racks × shelves × bins) |
| Racks, shelves, bins | `POST /zones/{id}/racks` · `PATCH /racks/{id}` · `POST /racks/{id}/shelves` · `PATCH /shelves/{id}` · `POST /shelves/{id}/bins` · `PATCH /bins/{id}` |
| Bin lookup | `GET /bins?q=&warehouse_id=&zone_id=` · `GET /bins/by-code/{code}` (scan) · `GET /bins/{id}/fit?product_id=&quantity=` (capacity check) |

### Location codes

Every bin has a unique location code built from its parents:

```
WH01 - ZA - R05 - S03 - B08
 |     |    |     |     +-- bin    (B + 2–3 digits)
 |     |    |     +-------- shelf  (S + 2 digits; level 1 = floor)
 |     |    +-------------- rack   (R + 2–3 digits; has a distance to the packing station)
 |     +------------------- zone   (Z + 1–2 letters; picking, bulk, cold, hazardous or returns)
 +------------------------- warehouse (WH + 2–4 digits)
```

- Codes are fixed after creation (they are printed on labels).
- **Bulk generation** creates up to 5,000 bins in one all-or-nothing transaction.
- Archiving a zone or rack also archives everything below it; restoring works one level at a time.
- Bins have a maximum weight and volume; `GET /bins/{id}/fit` checks whether more units fit on top of what the bin already holds.

### Permissions

| Data | Read | Change |
|------|------|--------|
| Categories, products | every logged-in user (customers: active only, without costs) | admin, manager |
| Suppliers and their offers | admin, manager, staff | admin, manager |
| Warehouse layout | admin, manager, staff | admin, manager |
| Users | admin | admin |
| Stock, movements, requests, cycle counts | admin, manager, staff | see [Inventory Operations](#inventory-operations) |
| Alerts | admin, manager, staff | admin, manager |
| Audit log | admin | nobody (append-only) |
| Orders, shipments, returns | warehouse roles; customers: their own | see [Orders & Fulfillment](#orders--fulfillment) |

### Demo data

```bash
# from the project root, after `alembic upgrade head`
python scripts/seed_database.py           # add demo data (safe to run again)
python scripts/seed_database.py --reset   # delete demo data and load it again (asks first)
```

Creates 4 demo users, 8 categories, 10 suppliers, 50 products (with valid EAN-13 barcodes), 60 supplier offers, warehouse **WH01** with 4 zones and 274 bins, **initial stock** for 49 products (one product per bin; chilled goods in cold storage, heavy goods in bulk), 6 low-stock alerts, one damage report waiting for approval, 4 carriers, 3 customers (Chris Customer is the `customer@example.com` login), 7 orders at different stages (created, backordered, reserved, picking, in transit, delayed, delivered and returned) and 3 supplier purchase orders (one overdue with an alert, one on its way that fills the backorder when received, one draft). Demo logins (development only):

| Email | Role | Password |
|-------|------|----------|
| `admin@example.com` | Admin | `Demo-pass-123` |
| `manager@example.com` | Manager | `Demo-pass-123` |
| `staff@example.com` | Staff | `Demo-pass-123` |
| `customer@example.com` | Customer | `Demo-pass-123` |

`--reset` only works when `APP_ENV` is `development` or `test`, and keeps users that are not demo users.


## Inventory Operations

Stock is tracked **per product and bin**:

```
available = on hand − reserved − damaged
```

Every change writes one **immutable movement** (the database refuses UPDATE and DELETE on `inventory_movements`) and one **audit record**, in the same transaction as the change. Stock can never go negative: the services and database CHECK constraints both enforce it, and concurrent changes to the same stock are refused with a 409 ("please retry") instead of being lost (optimistic locking).

| Operation | Effect | Who |
|-----------|--------|-----|
| Receive | on hand + (bin capacity is checked, including what is already stored) | admin, manager, staff |
| Transfer | out of one bin, into another; only available units move; total unchanged | admin, manager, staff (*) |
| Adjust: increase / decrease | units found / missing | admin, manager, staff (*) |
| Adjust: damage / restore / write off | mark damaged, sellable again, remove damaged units | admin, manager, staff (*) |
| Reserve / release | hold available units (orders reserve automatically); picking zones and racks near packing first | admin, manager |
| Cycle count | count a bin; a second person approves the differences | staff count, managers approve |

(*) **Manager approval ("four-eyes")**: staff adjustments that lose stock (decrease, damage, write-off) and staff transfers to another warehouse become **requests**. A request is checked when it is created and again, against the stock at that moment, when a manager approves it. Nobody can approve their own request or count.

**Alerts** are raised and resolved automatically after every stock change: *low stock* (available below the product's `min_stock`; critical at zero) and *bin over capacity*. There is at most one unresolved alert per cause; managers acknowledge or resolve them.

### Inventory endpoints

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/inventory?q=&warehouse_id=&zone_id=&bin_id=&product_id=` | Stock per product and bin |
| `GET` | `/inventory/products/{id}` | One product: totals and the bins that hold it |
| `GET` | `/inventory/movements?product_id=&bin_id=&movement_type=&since=&until=` | Movement history, newest first |
| `POST` | `/inventory/receive` | Receive goods into a bin |
| `POST` / `GET` | `/inventory/adjustments` | Adjust stock (`applied: false` = request); list adjustments |
| `POST` / `GET` | `/inventory/transfers` | Move stock; list transfers |
| `POST` | `/inventory/{adjustments\|transfers}/{id}/approve` · `/reject` · `/cancel` | Decide or withdraw a request |
| `GET` | `/inventory/approvals` | Requests waiting for a manager |
| `POST` / `GET` | `/inventory/reservations` · `/{id}/release` | Reserve, list and release stock |
| `GET` / `POST` | `/cycle-counts` · `/{id}` · `/{id}/lines` · `/submit` · `/approve` · `/reject` · `/cancel` | Cycle counts |
| `GET` | `/alerts?unresolved=&status=&alert_type=` · `/alerts/summary` | Alerts and the unresolved count |
| `POST` | `/alerts/{id}/acknowledge` · `/resolve` | Handle an alert (managers) |
| `GET` | `/audit-logs?entity_type=&entity_id=&actor_id=&action=` | Audit log (admins) |

### In the web app

- **Inventory**: stock per bin, "where is this product?", movement history, Receive / Move / Adjust forms with live capacity checks, **Approvals** (managers) or **My requests** (staff), and **Cycle counts**.
- **Alerts**: everything that needs attention, with a counter in the sidebar.
- **Audit log** (admins): who changed what and when, with old and new values.


## Orders & Fulfillment

Every order follows one state machine (project document, section 9.2). Invalid changes, such as cancelling a shipped order, are refused, and every change is written to the order's history (from, to, who, why).

```
created → confirmed → inventory_reserved → allocated → picking → picked
        → packing → packed → shipped → delivered → (returned)

exceptions: partially_allocated / backordered (not enough stock yet),
            on_hold (back to where it was), cancelled (before picking), delayed
```

| Stage | What happens |
|-------|--------------|
| **Place** | Prices are copied from the catalog; the shipping address from the customer; order numbers `SO-<year>-<sequence>` |
| **Confirm** | Stock is reserved at once from one warehouse, best bins first. Missing units make the order *partially allocated* or *backordered*; they are reserved automatically when stock arrives (urgent orders first) |
| **Allocate** | One picking task per reservation, along one route: farthest from packing first, then shelf and bin |
| **Pick** | The picker scans the bin and the product (SKU or barcode); a `pick` movement lowers on-hand and reserved. A **short pick** writes off the missing units, opens a cycle count for the bin and reserves a replacement from another bin if possible |
| **Pack** | The packer counts every line into the parcels (must equal what was picked) and records parcels and weight |
| **Ship** | Carrier, tracking number (given or generated) and expected delivery date (carrier transit time in working days) |
| **Track** | Events: in transit, out for delivery, delayed (raises a `delay_risk` alert), delivered (resolves it), exception. Overdue shipments can be marked delayed in one go |
| **Return** | Customers open returns for delivered units (never more than shipped). Staff inspect them: *restock* or *damaged*, into a returns-zone bin, with a `return` movement |

### Who can do what

| Action | Who |
|--------|-----|
| See orders, shipments, returns | warehouse roles: all; customers: only their own (other records answer 404) |
| Place, confirm, cancel an order | managers (for any customer); customers (for their own account) |
| Hold, release, retry a reservation, check delays | managers |
| Allocate, pick, pack, ship, add tracking events, inspect returns | admin, manager, staff |

### Order endpoints

| Method | Path | Description |
|--------|------|-------------|
| `GET` / `POST` | `/customers`, `/customers/{id}`, `/customers/me` | Customers (managers create and change them) |
| `GET` / `POST` | `/orders`, `/orders/{id}` | List (scoped) and place orders |
| `POST` | `/orders/{id}/confirm` · `/cancel` · `/hold` · `/release` · `/reserve` · `/allocate` | Status changes |
| `GET` / `POST` | `/picking-tasks` · `/{id}/start` · `/{id}/complete` | Picking work queue and scan confirmation |
| `GET` / `POST` | `/packing-tasks` · `/{id}/start` · `/{id}/complete` | Packing work queue |
| `GET` | `/carriers` | Active carriers |
| `GET` / `POST` | `/shipments`, `/shipments/{id}`, `/shipments/{id}/events`, `/shipments/check-delays` | Shipping and tracking |
| `GET` / `POST` | `/returns`, `/returns/{id}/inspect` · `/cancel` | Returns |

### In the web app

- **Orders**: customers see *My orders* and place their own; managers order for any customer and see the available stock per line. The order page shows the lines, shipment tracking, returns, the full timeline and the next possible actions.
- **Fulfillment** (warehouse roles): the picking queue with scan confirmation and short picks, and packing with counting, followed straight by shipping.
- **Shipments**: tracking and updates, *Check delays* (managers), and the **Returns** tab with inspection.

### Supplier purchase orders

New stock is ordered from suppliers with purchase orders (`PO-<year>-<sequence>`):

```
draft → ordered → partially_received → received
  (draft or ordered, nothing received yet) → cancelled
```

- **Draft** (managers): one supplier, one warehouse, several products. The unit cost comes from the supplier's offer (else the product's purchase cost) and the expected date from the longest lead time, unless entered. The supplier's minimum order quantity is checked.
- **Receive** (warehouse roles): line by line into bins of the PO's warehouse, also in several deliveries; never more than ordered, and the bin's weight and volume are checked. Each receipt is a normal `receipt` movement naming the PO, so waiting backorders are filled and low-stock alerts resolve at once.
- **Overdue**: *Check overdue* raises an `overdue_supplier` alert for every PO still waiting after its expected date (critical after a week). Full receipt or cancellation resolves it.

| Method | Path | Who |
|--------|------|-----|
| `GET` | `/purchase-orders` (`status`, `supplier_id`, `q`, `overdue`), `/purchase-orders/{id}` | admin, manager, staff |
| `POST` | `/purchase-orders`, `/{id}/order`, `/{id}/cancel`, `/check-overdue` | admin, manager |
| `POST` | `/purchase-orders/{id}/receive` | admin, manager, staff |

In the web app: **Purchase orders** (Warehouse section): list with filters and overdue marks, a form for new orders, and the receiving form with bin lookup.


## Dashboards & Reporting

KPIs from section 9.4 of the project document, computed from the operational tables so they always agree with the rest of the application. *Stock* KPIs describe the warehouse now; *period* KPIs count events in a chosen date range (UTC days, both ends included, default the last 30 days, at most 366 days).

| Area | KPIs |
|------|------|
| **Inventory** | stock value at cost and selling price, available / reserved / damaged units, low-stock and out-of-stock products, inventory turnover (cost of units picked ÷ average stock value), days of supply, value per category, per-product demand |
| **Fulfillment** | orders placed, shipped, delivered and cancelled per day, fulfillment time (confirmed → shipped) and order cycle time (placed → delivered) as average and median, on-time delivery rate, picking accuracy, orders by status |
| **Warehouse** | bin occupancy, weight and volume use per zone and in total, picks per zone |
| **Suppliers** | lead time (ordered → fully received) average, variance and standard deviation, on-time delivery rate, open and overdue purchase orders |

Earlier stock levels are rebuilt from the immutable movement history; demand means units *picked* for orders (receipts, transfers and corrections are not demand). Every KPI is tested on hand-built data whose answers are known in advance.

### Dashboard endpoints (`/api/v1/dashboards`)

| Method | Path | Who | Money values |
|--------|------|-----|--------------|
| `GET` | `/overview` | admin, manager, staff | admin, manager |
| `GET` | `/inventory` (`limit`) | admin, manager, staff | admin, manager |
| `GET` | `/fulfillment` | admin, manager, staff | none |
| `GET` | `/warehouse` | admin, manager, staff | none |
| `GET` | `/suppliers` | admin, manager, staff | admin, manager |

All take `date_from` and `date_to` (ISO dates). Customers receive 403.

### In the web app

- **Home page by role**: managers see KPI tiles, orders per day, stock status, the products running out first and the latest alerts for a chosen period; staff see today's work (to pick, to pack, shipped, delayed, low stock, purchase orders to receive); customers see their own orders and parcels.
- **Reports** (managers and staff): Inventory, Fulfillment, Warehouse and Suppliers tabs with KPI tiles, charts and tables; the tab and period stay in the address bar.
- **Every chart has a table view** with the exact numbers. Charts use a colour-blind-safe palette (validated), status shown with icons and words, never colour alone.
- **Export CSV** on every report tab: raw values (plain numbers, ISO dates, UTF-8) for Excel or pandas; staff exports leave out money; cells that look like spreadsheet formulas are neutralised. (Excel with German regional settings: open via *Data → From Text/CSV* and choose comma as separator.)
- The ML insight KPIs (forecast error, predicted stockouts, high-risk orders) follow in Phases 8 and 9.
