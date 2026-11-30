# Synthetic data

Real warehouse data is not available, so a generator creates a large, relationally consistent **two-year history** (section 11 of the project document). It is not random rows: a day-by-day simulation runs the warehouse with the same rules as the application (reservations, picking, capacity limits, status transitions), and business patterns are built in on purpose so the ML models in Phase 8 have something real to learn, plus controlled noise.

## Generate it

From the project root, with the virtual environment active and `ml/requirements.txt` installed:

```bash
python scripts/generate_data.py                          # small: 500 orders, a few seconds
python scripts/generate_data.py --size medium            # 50,000 orders, about 1-2 minutes
python scripts/generate_data.py --size full --replace    # 500,000 orders, about 20 minutes
```

| Option | Meaning |
|--------|---------|
| `--size` | `small` (development and CI), `medium`, `full` (analytics and ML training) |
| `--seed` | random seed (default `20261111`): the same size, seed and end date always give the same data |
| `--end-date` | last day of the history, `YYYY-MM-DD` (default: today) |
| `--database` | the SQLite file (default `database/warehouse_synthetic.db`, not committed) |
| `--replace` | delete an existing file first (otherwise it is never overwritten) |
| `--no-demo-users` | do not add the demo logins (they are only added in development anyway) |

The command prints one progress line per simulated month and runs five stages: master data and warehouse layout → two years day by day → the application's alerts on the last day (low stock, bins over capacity, delayed shipments, overdue purchase orders) → demo logins → validation. It ends with exit code 1 if any validation check fails.

To explore the data in the web app, point the backend at it in `.env` and log in with a demo account (e.g. `manager@example.com` / `Demo-pass-123`):

```
DATABASE_URL=sqlite:///./database/warehouse_synthetic.db
```

## Sizes

| | small | medium | full |
|---|---:|---:|---:|
| Warehouses / zones / racks / bins | 1 / 4 / 20 / 300 | 1 / 6 / 60 / 1,440 | 3 / 18 / 180 / 5,760 |
| Products / suppliers / customers | 50 / 10 / 200 | 500 / 30 / 2,000 | 2,000 / 100 / 10,000 |
| Orders (two years) | ~500 | ~50,000 | ~500,000 |
| Generation time (measured) | 3 s | 72 s | 18 min |

The full dataset has 499,179 orders with 1.26 million order lines, 1.37 million picking tasks, 489,248 shipments with 2.0 million tracking events, 42,045 returns, 67,923 purchase orders and 3.3 million inventory movements (about 2.6 GB). Daily demand per product (2,000 products × 730 days) is derived from the order lines in Phase 8.

## How it is generated

Generation follows the order of the project document, in `ml/data_generation/` (`pipeline.py` runs everything):

1. **Master data** (`generate_master_data.py`): categories, products with demand profiles, suppliers with their true reliability, customers, carriers.
2. **Warehouse layout** (`generate_warehouse_layout.py`): warehouses > zones > racks > shelves > bins with weight and volume limits.
3. **Two years, one day at a time** (`simulation.py`), each day in a fixed order:
   - **Purchasing** (`generate_purchasing.py`): opening stock; a simple reorder-point policy that ignores seasons and promotions on purpose (room for the ML reorder model); deliveries after the supplier's real lead time, waiting at the dock when bins are full.
   - **Shipping and returns** (`generate_shipments.py`): carriers, tracking events, delays, deliveries, returns inspected and put back into stock.
   - **Orders** (`generate_orders.py`): daily order count from the demand patterns, stock reserved like the application does, backorders retried after deliveries.
   - **Fulfillment** (`generate_fulfillment.py`): picking routes, short picks with write-offs and cycle counts, packing into parcels, a daily cut-off and picking capacity.
   - **Housekeeping**: weekly disposal of damaged goods and returns moved back to storage.
4. **Alerts** as the application would show them on the last day.

Rows are written in batches while the simulation runs, so memory stays manageable on a local PC.

## Built-in patterns (measured on the full dataset)

| Area | Pattern | Full dataset |
|------|---------|-------------:|
| Demand | weekdays busier than weekends | 1.90× orders per day |
| | November-December holiday peak | 1.28× |
| | growth: second year above the first | 1.09× |
| | fast movers: the top 20 % of products | 59 % of units |
| | intermittent ("lumpy") demand | 11 % of regularly sold products sell in bursts |
| | promotions | 1-3 per product and year (not for lumpy products), 1.5-3× demand |
| Baskets | products bought together (e.g. laptop with mouse, bag, dock) | 572 product pairs with lift > 3 |
| Suppliers | different lead times | 2.3 to 30.8 days on average |
| | less reliable in peak season | 39 % late vs 25 % |
| Delays | late deliveries overall | 9.3 % |
| | large orders (> 10 units) | 17.6 % vs 8.9 % late |
| | orders that waited for stock | 30.3 % vs 8.4 % late |
| | December | 17.6 % vs 8.0 % late |
| | carriers differ in reliability | 7.4 % to 13.8 % late |
| Warehouse | heavy goods (≥ 8 kg) on the lowest shelf | 58 % vs 24 % of light goods |
| | fast movers stored nearer to packing | 26 m vs 47 m picking distance |
| | bin capacity limits never exceeded | 0 bins over their limits |
| Noise | returns | 2.6 % of shipped units, 36 % of returned lines damaged |
| | short picks and stock corrections | 0.41 % of picking tasks, 22,988 adjustments |

## Validation

`ml/data_validation/validate_dataset.py` checks a generated database and writes a Markdown report (the generate command runs it automatically; it can also run alone: `cd ml` then `python -m data_validation.validate_dataset --size full`):

- **Integrity**: no orphan records, no negative stock, stock equal to the sum of its movement history, bins within their limits, reservations matching reserved stock, movements pointing to existing documents, order lines, statuses, shipments, cancellations, returns, purchase orders and picking tasks consistent.
- **Volume**: the counts of the size configuration (warehouses, bins, products, customers, orders ± 10 %, two years of history).
- **Patterns**: the 19 patterns above (skipped below 10,000 orders, where they cannot be measured reliably).

The full dataset passes all 49 checks: see the [validation report](../ml/data_validation/reports/full_dataset.md). CI generates and validates the small dataset on every push.
