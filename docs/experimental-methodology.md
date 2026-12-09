# Experimental methodology

All experiments are planned. Results and conclusions are pending until measurements and linked evidence exist. Compare a correct baseline against a focused change on the same data and environment.

## Workload configurations

| Dataset profile | Product count |
| --- | ---: |
| Small | 1,000 |
| Medium | 10,000 |
| Large | 100,000 |
| Extended | 1,000,000, subject to available resources |

Use **1, 10, 50, and 100 concurrent users** as configurable load levels. Start with Small and one user, then increase product count or concurrency in steps. Record skipped cells and the reason if Codespace CPU, memory, storage, or load-generator saturation makes a comparison impractical. These configurations express experimental demand. Verified capacity remains pending.

Record generator version and seed, product distribution and category skew, selectivity, active carts, stock distribution, and per-user think time. Use isolated read and checkout scenarios to attribute bottlenecks and a fixed recorded mixed workload to evaluate interactions. Calibrate arrival rate, ramp-up, warm-up, and measurement durations in a pilot before collecting comparison data. Record dependencies, source SHA, database settings and migration version, browser and hardware details, and the load-generator host or container.

## Measurements and comparison

- Reset to the same seeded snapshot for mutating runs. Keep read-only data, query mixes, page sizes, and user behavior fixed across paired runs. Record warm and cold cache states independently. Repeat each feasible pair at least three times and alternate baseline and candidate order.
- Record successful and failed request counts, timeouts, throughput, and API and checkout p50/p95/p99 from raw samples. Include the quantile method, sample counts, run-to-run spread, and separate outcome timings. Treat a sparsely sampled tail as uncertain. Capture frontend input-to-results and render times, database execution times, lock and pool waits, and sampled CPU, memory, and available I/O data.
- Use request IDs and timing spans to distinguish upstream, application, database, and browser time. Rank normalized queries by total execution time, call count, and mean time using `pg_stat_statements` when available. Use raw timings for percentiles. Capture `EXPLAIN (ANALYZE, BUFFERS)` for representative reads and compare row estimates, actual rows, sorting, and buffer use. It executes the statement, so collect write plans only against an isolated resettable fixture. Observe blocking pairs with `pg_stat_activity` and `pg_locks`. [PostgreSQL EXPLAIN](https://www.postgresql.org/docs/current/using-explain.html), [PostgreSQL query statistics](https://www.postgresql.org/docs/current/pgstatstatements.html)
- Run the same correctness assertions for each variant before comparing timing. Calculate absolute and percentage changes from paired runs, show variation, and report regressions alongside gains. In M4, set provisional latency and minimum effect thresholds based on baselines and freeze them before M5.
- Store a run manifest, exact commands and parameters, measurement exports, result and correctness summaries, relevant plans or profiles, and artifacts linked to their source SHAs. Use the [evidence register](evidence/README.md).

## E1 — Slow upstream API

- **Research question and hypothesis** — How does injected delay affect product freshness and import completion? Bounded async requests, caching, and carefully limited retries may improve completion or freshness without amplifying failures. Timeouts cap waits but may reduce successful imports.
- **Baseline configuration** — Sequential paged fetches, no cache or retries, fixed upstream delay and fault distribution, and a bounded request deadline.
- **Experimental configuration** — Vary timeout first, then test bounded async fetching, a cache with fixed TTL, and bounded retries with backoff for transient failures. Inject the same seeded delays and faults. For the concurrency comparison, expose independently addressable pages within one fixture revision and give both fetch variants the same page list. Keep cursor-dependent retrieval sequential. Test combined changes after isolated runs.
- **Variables and method** — Independent variables are delay/fault profile and fetch policy. Measure fetch and import latency, time to visible catalog refresh, failures, cache age and hit rate, and upstream call count. Replay the same fixture changes and assert transformed and persisted values.
- **Limitations and alternatives** — Simulated network faults omit real provider behavior. An import queue isolates latency but adds operational work. Longer TTL lowers load at the expense of freshness.
- **Observed results and conclusions** — Pending.

## E2 — Frontend lag

- **Research question and hypothesis** — Can bounded pages, debounced search, and targeted rendering changes improve interactive latency? Fewer rows and requests should reduce browser and server work while preserving the final search.
- **Baseline configuration** — Functionally paginated catalog with a relatively large allowed page size, eager requests per keystroke, and ordinary rendering.
- **Experimental configuration** — Reduce page size, add debounce with stale-response protection, then test memoization or virtualization when a profile shows a rendering hotspot. Compare one change at a time.
- **Variables and method** — Independent variables are page size, request policy, and rendering variant. Replay the same typing and navigation sequence with fixed browser and throttling settings. Measure input-to-results, render/commit time, request count, and stale-result violations. Check sort, filters, selection, and page traversal.
- **Limitations and alternatives** — Browser profiles are device-dependent. Debounce adds deliberate delay. Virtualization reduces node count but can complicate focus and accessibility. Request cancellation can complement debounce.
- **Observed results and conclusions** — Pending.

## E3 — Product search

- **Research question and hypothesis** — Which PostgreSQL strategy reduces text search latency while preserving catalog search semantics? Trigram indexes may improve selective case-insensitive substring searches as dataset size grows.
- **Baseline configuration** — Parameterized and wildcard-escaped `ILIKE` on name or description, deterministic sorting, baseline integrity indexes, and fixed search terms.
- **Experimental configuration** — Compare GIN trigram indexes for the name and description predicates. Evaluate GIN full-text search separately with token-based expected results because it changes matching semantics. [PostgreSQL trigram matching](https://www.postgresql.org/docs/current/pgtrgm.html), [PostgreSQL text search indexes](https://www.postgresql.org/docs/current/textsearch-indexes.html)
- **Variables and method** — Independent variables are search strategy, dataset size, term selectivity, and concurrency. Compare API latency, statement timing and buffers, throughput, index size, and import write cost. Use identical terms, check short, common, rare, and no-match searches, and compare ordered IDs for substring variants.
- **Limitations and alternatives** — Very short or common terms can favor a scan. Indexes consume space and write time. Full-text ranking and stemming may be desirable for a future contract. A dedicated search service adds synchronization and operational cost.
- **Observed results and conclusions** — Pending.

## E4 — Product filtering

- **Research question and hypothesis** — Can query shape, composite indexes, or cursor pagination improve selective filters and deep page traversal? An index aligned with a frequent filter and sort order may reduce scans and sorting.
- **Baseline configuration** — Parameterized category, inclusive price and rating predicates, and stable offset pagination with no performance-specific index.
- **Experimental configuration** — Compare fixed optional predicates with parameterized query shapes containing only active filters. Compare a targeted B-tree on category, price, and ID for price sort. Then compare keyset pagination using the same price/ID order and equivalent traversal.
- **Variables and method** — Independent variables are query shape, index, pagination method, selectivity, page depth, and workload. Capture plans, estimates, rows visited, buffers, timing, and p95 page latency. Verify equivalent ordered IDs over static data and test exact filter boundaries.
- **Limitations and alternatives** — Keyset pagination trades arbitrary page jumps for stable navigation. One composite index serves only some filter and sort shapes. Single-column indexes or bitmap scans may be preferable for mixed predicates.
- **Observed results and conclusions** — Pending.

## E5 — Checkout performance

- **Research question and hypothesis** — Are lock waits, round trips, or connection waits the main drivers of checkout tail latency? Shorter transactions and a pool sized to measured demand may reduce queuing while preserving stock integrity.
- **Baseline configuration** — Transactional checkout with ordered product row locks, per-line SQL, and a fixed documented pool. Compare both low-contention and shared-product carts.
- **Experimental configuration** — Compare batched reads/writes and reduced transaction work while preserving lock order. Then vary pool limits independently and evaluate the best candidates under the same workload.
- **Variables and method** — Independent variables are transaction shape, pool configuration, users, and hot-product ratio. Measure checkout p50/p95/p99, lock and pool waits, throughput, deadlocks, and outcomes. Reset stock and carts each run. Test rollback, duplicate submission, totals, and last-unit contention in addition to the load runs.
- **Limitations and alternatives** — Hot rows impose serialization. Increasing pool size may move queues into PostgreSQL. Conditional atomic inventory updates or optimistic retries can reduce explicit lock work, but high conflict rates may cause expensive retries.
- **Observed results and conclusions** — Pending.

## E6 — Git collaboration

- **Research question and hypothesis** — Can short-lived feature branches, early synchronization, and a regression gate reduce late merge conflicts or rework? Early synchronization should surface overlapping edits sooner, while tests expose errors introduced during resolution.
- **Baseline configuration** — Two scripted feature branches edit overlapping lines from the same `develop` SHA and integrate late. Include independent feature edits to demonstrate a clean merge.
- **Experimental configuration** — Replay equivalent work from the same base with earlier synchronization, smaller PRs, and a regression check at integration. Use new demo branches for repeatability.
- **Variables and method** — Independent variables are integration timing, change size, and the regression gate. Run the same scripted changes, log conflicts per PR, files affected, resolution time and attempts, and regression outcomes. Capture PRs, SHAs, and resolution notes. Attribute any real reviewer activity explicitly.
- **Limitations and alternatives** — Solo exercises simulate coordination and cannot establish team productivity gains. Practice effects can bias timing. GitHub Flow and trunk-based integration reduce long-lived branch maintenance but exercise fewer Gitflow paths.
- **Observed results and conclusions** — Pending.

## E7 — Continuous integration

- **Research question and hypothesis** — Do required automated checks detect failures before artifacts are promoted? A required check should stop a deliberately broken change and a repaired run should build and pass staging smoke tests.
- **Baseline configuration** — Record a clean candidate with manual checks and no automated promotion gate in the controlled comparison. Keep the deliberately broken candidate isolated in a PR or test environment.
- **Experimental configuration** — Run a passing revision, a deliberate test failure, and a repair through required checks. Verify integration, migrations, build, artifact reuse, staging smoke, and a manually gated production rehearsal.
- **Variables and method** — Independent variables are gate configuration and candidate state. Capture job status and time, whether merge or promotion was blocked, artifact digests, smoke results, and controlled approval or rollback evidence.
- **Limitations and alternatives** — Environment protection depends on repository capabilities, and a Compose rehearsal cannot establish hosted availability. Scheduled batch validation lowers per-PR compute at the expense of slower feedback.
- **Observed results and conclusions** — Pending.
