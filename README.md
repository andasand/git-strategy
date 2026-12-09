# Git strategy and performance engineering laboratory

**MSIT 5250 · Unit 4 · M1**

This project connects software engineering theory to implementation, controlled experiments, and measured outcomes. One synthetic e-commerce application supports two case studies. The first investigates Git collaboration and automated quality gates. The second investigates latency in product ingestion, catalog search and filtering, and checkout under load.

The planned storefront covers browsing, text search, category, price and rating filters, sorting, pagination, product details, cart management, simulated checkout, and order history. A controlled upstream API supplies synthetic product data for backend transformation and display.

## M1 scope and technology

M1 defines the requirements, architecture, data model, Git strategy, CI/CD design, and experimental protocol. Application code, database migrations, GitHub Actions workflows, and performance experiments begin in later milestones with approval.

| Area | Planned tools |
| --- | --- |
| Frontend | React, TypeScript, Vite, Vitest |
| Backend | Python, FastAPI, psycopg, Pytest |
| Persistence | PostgreSQL, versioned SQL migrations |
| Performance | Locust, browser performance tooling, PostgreSQL query diagnostics |
| Environment | Docker Compose, GitHub Codespaces |
| Delivery and documentation | Git, GitHub, GitHub Actions, Markdown, Mermaid |

## Roadmap

| Milestone | Deliverable |
| --- | --- |
| M0 | GitHub repository and account screenshot |
| M1 | Requirements, architecture, Git strategy, CI/CD design, and traceability |
| M2 | Working application foundation, PostgreSQL, tests, and CI |
| M3 | Collaboration and quality-gate demonstrations |
| M4 | Synthetic workloads, baselines, and bottleneck diagnosis |
| M5 | Targeted changes and measured comparisons |
| M6 | Evidence-backed academic report and GitHub screenshot |

## Documentation

- [Assignment requirements](docs/assignment-requirements.md)
- [Project requirements and acceptance criteria](docs/project-requirements.md)
- [Architecture](docs/architecture.md) and [conceptual data model](docs/data-model.md)
- [Git strategy](docs/git-strategy.md) and [CI/CD design](docs/ci-cd-design.md)
- [Experimental methodology](docs/experimental-methodology.md) and [requirements traceability](docs/requirements-traceability.md)
- [Milestone roadmap](docs/roadmap.md), [architecture decisions](docs/decisions/README.md), and [evidence register](docs/evidence/README.md)

The frontend, backend, database, benchmarks, tests, scripts, and GitHub workflows paths are placeholders for later milestones. See [AGENTS.md](AGENTS.md) for project-wide engineering instructions.
