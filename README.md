# PlusERP

A complete, integrated Enterprise Resource Planning system. It has 10 business modules (plus administration) on **one shared database**, with **real-time** updates across every screen. It is **metadata-driven and customizable**, offers **centralized cross-module reporting and analytics**, and integrates through REST, API keys, webhooks and EDI.

It needs nothing beyond Python 3.10+: the backend uses only the standard library, and the web UI is plain HTML/CSS/JavaScript with no build step.

```bash
python3 backend/server.py --seed        # first run: creates data/erp.db with 12 months of demo history
python3 backend/server.py               # later runs keep your data
# open http://localhost:8080   → admin / admin123
# web store: http://localhost:8080/shop      API spec: http://localhost:8080/api/openapi.json
python3 -m unittest discover -s tests -v   # end-to-end test suite
```

The demo data is a fictional manufacturer, *Plus Industries*, with 12 months of history. Demo users (password `demo123`) show role-based access: `ceo`, `finance`, `hr`, `sales`, `scm`, `planner`, `qa`.

---

## Modules

| # | Module | What's in it |
|---|--------|--------------|
| 1 | **Financial Management** | Chart of accounts, double-entry general ledger (journal entries, posting, reversal, period lock), AR (customer invoices, receipts) and AP (vendor bills, payments), budgets by account/cost centre, fixed assets (straight-line depreciation, disposal with gain/loss), bank accounts and transfers. Reports: trial balance, P&L, balance sheet, direct cash flow, AR/AP aging, budget vs actual. |
| 2 | **Human Capital** | Employees and personnel files, departments and positions, payroll runs (overtime from attendance, unpaid leave, benefits deductions, social security, progressive tax brackets, GL posting, salary payment), attendance (auto hours, overtime, lateness), leave requests and approval, performance reviews, recruitment (openings, candidate pipeline, hire → employee), training, benefit plans and enrolments. |
| 3 | **Supply Chain** | Items, multi-warehouse stock with reservations, stock movements, moving-average costing, adjustments and transfers, demand forecasting (Holt exponential smoothing with confidence bounds), purchase requisitions → POs (grouped by preferred supplier), PO approval limits, goods receipt, supplier evaluations and automatic scorecards, carriers, shipments. |
| 4 | **Manufacturing** | Multi-level BOMs with scrap %, routings, work centres, master production schedule, **MRP** (low-level-code netting of sales, MPS and forecast against stock, open POs, production and reservations, plus reorder-point replenishment), production orders (release with material check and reservation, start, completion with backflush, labour costing and absorption), shop-floor logs, maintenance orders, capacity load. |
| 5 | **Sales & Distribution** | Customers, sales orders (price lists, best-discount rules, tax, credit-limit check), confirmation with stock reservation (shortages auto-create production orders or requisitions), delivery (stock issue, shipment, COGS journal), invoicing, channels, deliveries. |
| 6 | **CRM** | Leads with automatic scoring, lead → customer + contact + opportunity conversion, opportunity pipeline (kanban), win → sales order, contacts, interactions, support tickets (resolve, escalate to CAPA), campaigns with lead attribution. |
| 7 | **Projects** | Projects, tasks with dependencies and milestones (Gantt), timesheets costed at loaded labour rate, project expenses posted to the GL with a project dimension, earned-value health (CPI, forecast at completion). |
| 8 | **Quality** | Incoming inspections (auto-created on receipt), in-process and final inspections (auto-created on production completion), test results, CAPA with root-cause method. A failed inspection opens a CAPA and lowers the supplier's rating; a supplier whose rating drops below 2.5 moves to probation. |
| 9 | **Business Intelligence** | Executive dashboard, KPI definitions with targets, predictive analytics (revenue forecast, 13-week cash projection, stock-out prediction, customer churn risk, asset failure risk), a drag-free report builder over any entity, saved reports. |
| 10 | **Enterprise Services** | EAM assets and preventive maintenance scheduling, risk register and heat map, compliance controls (SOX, ISO, GDPR…), contracts with renewal, knowledge base, **e-commerce** storefront (`/shop`), **API keys**, **webhooks**, **EDI** (X12 850 inbound → sales order; X12 810 outbound invoices). |
| — | **Administration** | Users, roles and permissions, runtime custom fields, automation rules, settings, audit log, notifications. |

## How the requirements are met

**One shared database, fully integrated.** Every module reads and writes the same SQLite database (`data/erp.db`). There is no copying between modules, so a business event updates all affected areas in one atomic transaction. Shipping a sales order, for example, issues stock (inventory), creates a shipment (logistics) and posts COGS (finance). Receiving a PO updates stock and its moving-average cost, posts the AP journal, creates the bill, queues an incoming inspection and scores the supplier. Production completion consumes components, values the finished goods, absorbs labour into inventory and queues a final inspection. Nested operations use SAVEPOINTs, so a failure part-way through leaves **no partial effects**. The test suite checks that after every process the trial balance balances, the balance sheet balances, and the stock sub-ledger equals GL account 1200.

**Real time.** Every committed change is published on an in-process event bus. The UI holds a Server-Sent Events stream (`/api/events`), so lists, dashboards, KPI tiles and open records refresh themselves, and notifications appear as toasts. Webhooks subscribe to the same bus. Events are published only after commit, so nobody sees uncommitted data.

**Customizable.** The whole system is generated from `backend/metadata.py`: schema, migrations, REST API, OpenAPI spec, list and kanban screens, forms, related-record tabs, report-builder fields and permissions. You can customize at three levels:
1. *Runtime, no code:* add **custom fields** to any entity (Administration → Custom Fields). The column is added live and appears in forms, lists, CSV import/export and the report builder. Define **automation rules** (on create/update/action, when a condition holds → notify, set a field or call a webhook). Tune **settings** such as tax rate, PO approval limit, tax brackets, social security rate, incoming inspection on/off, negative stock, period lock date and labour burden. Edit **roles** with per-module read/write permissions, and **KPI targets**.
2. *Configuration:* add an entity or field in `metadata.py`. The table is migrated automatically on start, and the API and UI pick it up.
3. *Process logic:* add a hook (`@hook("before_save", "entity")`) or an action (`@action("entity", "name")`) in `services.py`. The action button appears automatically, gated by its `when` condition.

**Centralized, cross-module reporting.** 21 built-in reports, the executive dashboard, per-module overviews, KPIs against targets, predictive analytics and an ad-hoc **report builder** (group by any field or month/year, count/sum/avg/min/max, chart or table, saved reports). All of them query the single database directly.

**Scalable.** The API is stateless apart from session tokens. It runs on a threaded HTTP server with a pooled connection per request, SQLite in WAL mode (concurrent readers, serialised writers), and indexes on every foreign key, status and date column. It is paged everywhere. A local load test of 20 concurrent clients with mixed reads and writes sustained about 270 requests/s with no errors (p95 157 ms) on one process. See *Scaling further* for the larger-enterprise path.

## Architecture

```
frontend/  index.html · styles.css · charts.js (SVG charts) · app.js (SPA) · shop.html (storefront)
backend/
  metadata.py     ← single source of truth: ~80 entities across 11 modules, fields, workflow actions, menus
  db.py           ← shared DB, schema migration, transactions + savepoints, audit trail, event bus, generic CRUD
  services.py     ← cross-module business logic, GL posting, inventory costing, MRP, payroll, automation, webhooks
  reports.py      ← financial statements, operational reports, KPIs, forecasting/predictive models, report builder
  integration.py  ← EDI X12 850/810, e-commerce API, OpenAPI generator
  auth.py         ← PBKDF2 passwords, session tokens, API keys, role permissions
  server.py       ← REST API, SSE stream, static files
  seed.py         ← demo company built by running the real processes month by month
tests/test_e2e.py ← end-to-end tests over HTTP
```

### API in brief
| Endpoint | Purpose |
|---|---|
| `POST /api/login` | `{username,password}` → bearer token (or send `X-API-Key`) |
| `GET /api/meta` | entities, fields (including custom), modules, actions (filtered by role) |
| `GET/POST /api/e/{entity}` | list (`q`, `sort`, `page`, `limit`, `field=value`, `field__gte`, `__lte`, `__in`, `__like`) / create (with `lines`) |
| `GET/PUT/DELETE /api/e/{entity}/{id}` | read (with lines and labels) / update / delete |
| `POST /api/e/{entity}/{id}/action/{name}` | workflow actions: confirm, deliver, invoice, pay, receive, release, complete… |
| `GET /api/e/{entity}/export.csv` · `POST …/import` | bulk CSV |
| `POST /api/actions/{run_mrp, run_depreciation, convert_all_requisitions, generate_forecasts, schedule_due_maintenance}` | batch processes |
| `GET /api/reports/{name}` · `POST /api/report-builder` · `GET /api/dashboard, /analytics, /kpis` | reporting |
| `GET /api/events` | Server-Sent Events stream of every change |
| `POST /api/edi/inbound` | X12 850 text → confirmed sales order |
| `GET /api/shop/catalog` · `POST /api/shop/order` · `GET /api/shop/order/{no}` | public storefront API |

The full machine-readable spec is at `/api/openapi.json`.

### Configuration
Environment variables: `PORT` (default 8080), `HOST`, `ERP_DB` (database path), `ERP_POOL_SIZE` (connection pool, default 32), `ERP_LOG=1` (request log).

## Scaling further (larger enterprises)
The current build is a complete, working system and suits a single server for a mid-sized company. For large multi-site deployments, these are the next steps. **None of them is implemented yet.**
- **PostgreSQL.** All SQL lives in `db.py`, `services.py` and `reports.py` and is mostly portable. Swap the connection layer, replace SQLite-specific functions (`julianday`, `date('now',…)`, `ON CONFLICT` upserts) and use row-level locking instead of the global write lock to get parallel writers.
- **Multiple app servers** behind a load balancer. Move sessions to Redis or JWT, and replace the in-process event bus with Redis pub/sub or Postgres `LISTEN/NOTIFY` so SSE fans out across nodes.
- **Background workers** for MRP, forecasting and webhooks (a queue such as RQ or Celery), plus read replicas or a warehouse for heavy BI.
- **Multi-company and multi-currency**, **approval workflows** with several steps, **SSO** (OIDC/SAML) and field-level security.

## Known limitations
- Single currency per installation, and one tax rate applied to sales orders.
- Payroll uses a configurable but simplified tax model (brackets and a flat social-security rate). Real deployments need jurisdiction-specific rules.
- EDI supports X12 850 inbound and 810 outbound, with a simplified parser (no AS2 transport or 997 acknowledgements).
- Webhook delivery is fire-and-forget (no retry queue).
