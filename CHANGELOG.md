# Changelog

The platform was built in ten phases; each one ends with passing CI and a version.

## v1.0.0: Hardening, CI/CD and documentation (Phase 10)

- **Tests**: coverage measured in CI (backend 97 %, minimum 96 %; frontend 92 % of lines,
  minimum 90 %); end-to-end business scenarios through the API (order to return, low
  stock to supplier delivery, ML reorder to received stock); whole-app flows in the
  browser (login, roles, logout, sessions); every API call of the web app checked
  against the backend's routes.
- **Security** ([docs/security.md](docs/security.md)): failed-login limit, security
  headers, strict CORS, clean server errors with a reference, a test that every
  endpoint needs a login, security lint rules, weekly dependency audits.
- **Speed** ([docs/performance.md](docs/performance.md)): all 44 page calls within
  their limits on 500,000 orders (stock history 6 s → 22 ms, order search 1.4 s →
  33 ms), with a repeatable benchmark script.
- **ML**: checks that the selected models load and their predictions are complete and
  valid (in ML CI); a *Train models* workflow started by hand.
- **Delivery**: a release package (project, built web app, install guide, checksum),
  smoke-tested on every push and published as a GitHub Release on a version tag.
- **Documentation** ([docs/](docs/README.md)): user guide, architecture, API and
  database reference generated from the code, ML, demo scenario, screenshots.
- **Demo**: `scripts/prepare_demo.py` prepares a demo database in one command.
- **Fixes**: "Ready to ship" lists every packed order (it used to miss new ones once
  more than 100 orders had been packed, found in the final demo run); the demo customer
  login is linked to a customer; the audit-log filters list every action (ML decisions
  included); development leftovers removed from the menu.

## v0.9.0: ML in the application (Phase 9)

Predictions of the selected models in the app: product forecasts, reorder and slotting
recommendations with approve/reject (approving a reorder drafts a purchase order), delay
risk on orders, ML numbers on the dashboard, and checks of predictions against reality.

## v0.8.0: ML experimentation (Phase 8)

Six use cases trained and compared: baselines against TensorFlow/Keras networks on a
chronological split, a model registry, and comparison reports.

## v0.7.0: Synthetic data platform (Phase 7)

A realistic, validated two-year dataset (up to 500,000 orders) generated with one command.

## v0.6.0: Dashboards and reporting (Phase 6)

Role-specific KPI dashboards, reports for inventory, fulfillment, warehouse and
suppliers, and CSV export.

## v0.5.0: Order fulfillment (Phase 5)

The complete order lifecycle (reservation, picking, packing, shipping, tracking),
returns, and supplier purchase orders.

## v0.4.0: Inventory operations (Phase 4)

Stock at bin level with an immutable movement history, transfers, adjustments with
approvals, cycle counts, alerts, and the audit log of every change.

## v0.3.0: Master data and warehouse layout (Phase 3)

Products, categories, suppliers, the warehouse → zone → rack → shelf → bin layout, and
the user administration page.

## v0.2.0: Authentication and authorization (Phase 2)

Login with access and refresh tokens, four roles and role checks on every endpoint and
page.

## v0.1.0: Project foundation (Phase 1)

The running skeleton of frontend, backend, database and CI.
