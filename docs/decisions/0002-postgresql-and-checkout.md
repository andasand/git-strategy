# ADR-002 — PostgreSQL, explicit SQL, and atomic checkout

**Status** — Accepted for M1 design.

Use PostgreSQL, psycopg, and versioned SQL migrations. Keep query text and bound parameter values separate, use deterministic sort allowlists, and own transactions in the application service. Checkout uses ordered row locks, exact decimal amounts, one atomic commit, and idempotency scoped to the synthetic user.

Explicit SQL makes query changes and execution plans easy to compare. It adds manual mapping and migration ordering work. Record applied versions and test fresh and upgrade paths before promoting a release. Start with integrity constraints and postpone tuning indexes to E3 and E4.

SQLAlchemy could centralize mapping and Alembic could automate parts of migration management, but generated SQL and migration review would add another layer to the experiments. SQLite reduces local setup and lacks the PostgreSQL planner, indexing, and concurrency behavior the case study needs. Optimistic inventory updates remain an E5 alternative when observed lock contention justifies comparison.
