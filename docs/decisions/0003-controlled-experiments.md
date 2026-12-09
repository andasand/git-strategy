# ADR-003 — Controlled upstream and performance experiments

**Status** — Accepted for M1 design.

Use a simulated HTTP API with seeded fixture pages and repeatable latency and fault settings. Import the result into PostgreSQL through a validation and transformation service. Generate catalog and workload fixtures deterministically, use Locust for concurrent HTTP load, and use browser and PostgreSQL profiling for component timing.

This separates upstream variability from catalog read latency and supports paired tests. Synthetic distributions and simulated traffic limit external validity. Locust can model user state and cart flows in Python, but HTTP clients omit rendering and device effects.

A public API would add realism with uncontrolled latency, quotas, and dataset drift. In-process fixtures simplify unit tests but omit the network path for E1. k6 is a reasonable alternative to Locust if the workload is better expressed in JavaScript, with a second scripting toolchain to maintain. Revisit choices after collecting baselines and keep cache, indexing, and UI tuning in separate variants.
