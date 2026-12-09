# ADR-001 — Modular monolith and storefront toolchain

**Status** — Accepted for M1 design.

Use React, TypeScript, and Vite for a separate storefront and Python with FastAPI for a modular backend. Pair Vitest with browser component logic and Pytest with backend services and PostgreSQL integration. Run the components in Compose locally and in Codespaces.

The separate browser surface makes UI rendering and network requests measurable. A typed HTTP surface and focused modules make import, catalog, and checkout independently testable within one backend process. The two toolchains require version pinning and a maintained HTTP contract.

Server-rendered templates would reduce build tooling but provide fewer client rendering experiments. A full-stack JavaScript stack would share one runtime and type ecosystem but change the Python learning path. Microservices would offer separate scaling controls at the expense of extra networking and operational variables. Local Docker is the fallback when Codespaces quotas or capacity constrain testing.
