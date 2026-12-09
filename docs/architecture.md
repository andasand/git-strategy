# Application architecture

Use a modular monolith with a separate browser client. Docker Compose will run the frontend, FastAPI backend, PostgreSQL, and a synthetic upstream API. Codespaces is the reference workspace. The same topology can run on a local Docker host.

```mermaid
flowchart LR
    UI["React storefront"] -->|HTTP JSON| API["FastAPI route and input validation"]
    API --> Catalog["Catalog service"]
    API --> Cart["Cart and checkout service"]
    API --> Orders["Order history service"]
    Runner["Import command and experiment driver"] --> Import["Product ingestion service"]
    Import -->|Paged synthetic JSON| Upstream["Controlled upstream API"]
    Import --> Data["psycopg persistence and transaction boundaries"]
    Catalog --> Data
    Cart --> Data
    Orders --> Data
    Data --> DB[("PostgreSQL")]
    API --> Obs["Structured logs and latency measurements"]
    DB --> Obs
```

## Components and data flow

| Planned path | Responsibility |
| --- | --- |
| `frontend/` | Catalog, details, cart, checkout, and order history. The client sends validated query inputs, shows loading and error states, and handles stale responses. |
| `backend/` | Typed HTTP routes, application services, an upstream adapter, and SQL persistence. Services enforce business rules and own transaction boundaries. |
| `database/` | Versioned SQL migrations and later candidate index migrations. |
| `benchmarks/` | Locust scenarios, browser workloads, SQL diagnosis recipes, approved run configuration, and comparisons. |
| `tests/` | Cross-component fixtures and integration or regression suites. Component unit tests may live beside the component. |
| `scripts/` | Deterministic dataset generation, import and reset commands, and local smoke checks. |
| `.github/workflows/` | Planned GitHub Actions definitions. M1 has an empty placeholder. |

The import command requests paged fixture JSON with a bounded upstream timeout. The ingestion service validates each product, maps stable source IDs, normalizes categories, parses decimal prices, and writes valid records in bounded transactions. Re-import updates catalog fields and initializes stock only for new products. Report rejected record counts and source IDs. The browser queries the persisted catalog during shopping, so storefront reads do not depend on upstream availability. E1 measures the import path and time until refreshed products appear.

The HTTP contract will cover `GET /products`, `GET /products/{id}`, cart reads and item mutations, `POST /checkout`, and `GET /orders`. Catalog requests support bounded pages, a stable ID tie-breaker, and allowlisted sort fields. Catalog prices and ratings have fixed decimal representation. Cart ownership comes from a server-controlled synthetic session. Checkout resolves prices and inventory on the server and uses an idempotency key scoped to the synthetic user. Sessions and deployment access are limited to the controlled lab.

Bind SQL parameters and scope cart and order operations to their actor. Configure connection pools, timeouts, secrets, and upstream latency via environment settings. Add correlation IDs, route timing, safe error classifications, and separate upstream, pool wait, SQL, and checkout timing so slow requests can be attributed to individual stages.

Use basic relational constraints and bounded requests for the baseline. Postpone performance-specific indexes, caching, debouncing, and pool tuning until the relevant comparison is defined. See the [data model](data-model.md), [experiment protocols](experimental-methodology.md), and [decision records](decisions/README.md).
