# Digital Warehouse Operations and Fulfillment Platform

[![Backend CI](https://github.com/OmPatil2806/Digital-Warehouse-Operations-and-Fulfillment-Platform/actions/workflows/backend-ci.yml/badge.svg?branch=main)](https://github.com/OmPatil2806/Digital-Warehouse-Operations-and-Fulfillment-Platform/actions/workflows/backend-ci.yml)
[![Frontend CI](https://github.com/OmPatil2806/Digital-Warehouse-Operations-and-Fulfillment-Platform/actions/workflows/frontend-ci.yml/badge.svg?branch=main)](https://github.com/OmPatil2806/Digital-Warehouse-Operations-and-Fulfillment-Platform/actions/workflows/frontend-ci.yml)
[![ML CI](https://github.com/OmPatil2806/Digital-Warehouse-Operations-and-Fulfillment-Platform/actions/workflows/ml-ci.yml/badge.svg?branch=main)](https://github.com/OmPatil2806/Digital-Warehouse-Operations-and-Fulfillment-Platform/actions/workflows/ml-ci.yml)
[![Security](https://github.com/OmPatil2806/Digital-Warehouse-Operations-and-Fulfillment-Platform/actions/workflows/security.yml/badge.svg?branch=main)](https://github.com/OmPatil2806/Digital-Warehouse-Operations-and-Fulfillment-Platform/actions/workflows/security.yml)
[![Delivery](https://github.com/OmPatil2806/Digital-Warehouse-Operations-and-Fulfillment-Platform/actions/workflows/delivery.yml/badge.svg?branch=main)](https://github.com/OmPatil2806/Digital-Warehouse-Operations-and-Fulfillment-Platform/actions/workflows/delivery.yml)
![Version](https://img.shields.io/badge/version-v1.0.0-blue)
![Python](https://img.shields.io/badge/python-3.12-3776AB?logo=python&logoColor=white)
![Node](https://img.shields.io/badge/node-22.22%2B-339933?logo=nodedotjs&logoColor=white)
![License](https://img.shields.io/badge/license-MIT-green)

A full-stack warehouse platform, **from goods receipt to shipment**, with six
**TensorFlow/Keras** models that help decide: what to reorder, where to store it, which
parcels will be late. Every model must beat a simple baseline on unseen data before it is used.

**FastAPI · React · SQLite · TensorFlow** · tested end to end · `v1.0.0`

| | |
|---|---|
| ![Manager dashboard](docs/screenshots/dashboard-manager.png) **Manager dashboard**: stock, orders, deliveries, alerts and ML insights | ![ML insights: reorder](docs/screenshots/ml-reorder.png) **Reorder**: products likely to run out, with what to order and why |
| ![Product page](docs/screenshots/product-forecast.png) **Product page**: stock per bin, 30-day demand forecast, related products | ![Fulfillment](docs/screenshots/fulfillment-staff.png) **Fulfillment**: picking route, scan checks, packing and shipping |

## Highlights

- **Complete warehouse flow**: receiving, bin-level stock, orders, picking routes,
  packing, shipping, tracking and returns, all through a REST API.
- **Four roles**: Admin, Manager, Staff and Customer, each with their own pages and
  permissions (JWT, role checks on every endpoint).
- **Traceable**: every stock change is an immutable movement; every business change is in
  the audit log with old and new values.
- **Six ML use cases**, trained offline on a two-year simulated dataset (500,000 orders)
  and shown where decisions are made; approving a reorder drafts a purchase order.
- **Honest evaluation**: chronological split, the same test for baselines and networks,
  and a check of the predictions against what really happened.
- **Production habits**: 1,480+ automated tests, security review, speed check on 500,000
  orders, CI/CD with a tested release package.

## Machine learning

| Use case | Selected model | Result on unseen data |
|---|---|---|
| Demand forecasting | LSTM | 35.1 % error vs 41.2 % (moving average) |
| Reorder recommendation | LSTM | stockout PR-AUC 0.328 vs 0.166 (reorder-point formula) |
| Movement classification | ABC analysis (baseline) | fast class carries 79 % of picks |
| Slotting | Dense suitability network | 49.8 % less estimated picking time |
| Order-delay prediction | LSTM on order events | PR-AUC 0.119 vs 0.116 (delays are mostly chance) |
| Product recommendation | Frequently bought together (baseline) | right product in the top 10 for 56 % of baskets |

Where a baseline is as good, the baseline is used. Details: [docs/ml.md](docs/ml.md).

## Architecture

```mermaid
flowchart LR
    UI["React web app"] -->|REST + JWT| API["FastAPI backend"]
    API --> DB[("SQLite")]
    ML["ML pipeline<br/>TensorFlow/Keras"] -->|predictions| DB
    DB -->|history| ML
```

The API only reads stored predictions, so it needs no TensorFlow and stays fast.
More in [docs/architecture.md](docs/architecture.md).

## Quick start

Needs **Git**, **Python 3.12** and **Node.js 22.22+**. Commands for Windows PowerShell.

```powershell
git clone https://github.com/OmPatil2806/Digital-Warehouse-Operations-and-Fulfillment-Platform.git
cd Digital-Warehouse-Operations-and-Fulfillment-Platform
Copy-Item .env.example .env
py -3.12 -m venv .venv; .\.venv\Scripts\Activate.ps1
pip install -r backend/requirements-dev.txt
```

**Demo with trained models** (about 30 minutes, once):

```powershell
python scripts/prepare_demo.py
```

It prints the last steps: point `DATABASE_URL` in `.env` to the demo database, then start
the two parts in two terminals:

```powershell
cd backend; uvicorn app.main:app --port 8000      # API, docs at http://localhost:8000/docs
cd frontend; npm install; npm run dev             # web app at http://localhost:5173
```

Log in as `manager@example.com` (or `admin@`, `staff@`, `customer@`), password
`Demo-pass-123`. The [demo scenario](docs/demo-scenario.md) walks through all four roles.

## Tests and quality

| Part | Tests | Checks |
|---|---|---|
| Backend | 708 tests, 97 % coverage | Ruff (with security rules), Black, migrations, API smoke test |
| Frontend | 453 tests, 92 % of lines | ESLint, Prettier, TypeScript, production build |
| ML | 322 tests | quick training, scoring and model checks on a small dataset |

```powershell
cd backend; pytest --cov; ruff check .; black --check .
cd frontend; npm test; npm run lint; npm run typecheck
cd ml; pytest
```

Every push runs GitHub Actions (backend, frontend, ML, security, delivery). A version tag
publishes a GitHub Release with the tested package.

## Documentation

| | |
|---|---|
| [User guide](docs/user-guide.md) | what each role does, step by step |
| [Features](docs/features.md) | every module and endpoint group in detail |
| [Architecture](docs/architecture.md) · [API](docs/api.md) · [Database](docs/database.md) | how it is built |
| [Machine learning](docs/ml.md) · [Synthetic data](docs/synthetic-data.md) | data, models, results |
| [Security](docs/security.md) · [Performance](docs/performance.md) | security review and speed check |
| [Demo scenario](docs/demo-scenario.md) · [Changelog](CHANGELOG.md) | presenting it; what changed per version |

## Author

**Om Dipak Patil**, MSc AI & Data Science · [MIT License](LICENSE)
