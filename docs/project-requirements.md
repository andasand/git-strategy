# Project requirements

All criteria below are planned for later verification. Numeric workload settings and performance targets remain provisional until baselines are available.

## Functional requirements

| ID | Requirement | Acceptance criteria |
| --- | --- | --- |
| FR-01 | Retrieve synthetic product information from a controlled API | An integration test reads a fixture page and follows its continuation. Upstream failure terminates within the configured policy and produces a typed error. |
| FR-02 | Validate and transform incoming products | Valid records yield expected stable IDs, normalized categories, and exact decimal prices. Missing IDs, malformed decimals, or invalid inventory are reported without persisting those records. |
| FR-03 | Store products in PostgreSQL | A fresh migration and two imports of the same fixture yield one row per upstream ID. A permitted catalog update persists while inventory remains owned by checkout after initial creation. |
| FR-04 | Browse a paginated catalog, sort results, and view product details | On a seeded catalog, the storefront renders the requested bounded page and allowed sort with a stable ID tie-breaker. Opening a product renders its fixture details and an unknown ID returns 404. |
| FR-05 | Search by product name or description | Seeded name and description matches return the expected case-insensitive literal substring results, including terms containing wildcard characters. No match returns an empty list. |
| FR-06 | Filter by category, price, and rating | Tests check category matches, inclusive minimum and maximum prices, inclusive minimum rating, combined search and filters, empty results, and rejection of inverted or out-of-domain bounds. |
| FR-07 | Manage a shopping cart | A synthetic user can add an item, update its positive quantity, and remove it. Invalid quantities and cross-user cart access are rejected. |
| FR-08 | Process simulated checkout | Checkout creates one order and its price snapshots, updates inventory, and closes the cart in one commit. An injected pre-commit failure rolls back all writes. Replaying a successful checkout with the same request key returns the original order. |
| FR-09 | Maintain consistent inventory | Competing carts requesting the last unit produce exactly one successful order. Inventory stays nonnegative and stock consumed equals the committed order quantities. |
| FR-10 | Display a user's order history | A synthetic user sees only their own orders, newest first with a stable tie-breaker, including quantities and snapshot totals. A user with no orders sees an empty list. |
| FR-11 | Record errors and performance metrics | A controlled failure produces a structured event with a request ID and safe error classification. API and checkout p50, p95, p99, sample counts, and error rates can be calculated from recorded requests. |
| FR-12 | Generate reproducible synthetic datasets | Identical generator version, seed, and profile produce equal product counts and matching hashes of canonical output. Dataset profiles and reset steps are recorded. |
| FR-13 | Support controlled performance experiments | A recorded run specifies commit, seed, configuration, workload, and repetitions and yields correctness outcomes and raw measurement artifacts. A second run can use the same inputs. |
| FR-14 | Automate testing and deployment verification | A valid change passes required jobs. A deliberate failure blocks the gate. A verified artifact starts with PostgreSQL, passes migration and smoke checks, and requires approval before production promotion where supported. |

## Non-functional requirements

| ID | Quality | Acceptance criteria |
| --- | --- | --- |
| NFR-01 | Performance | Report API route and checkout latency, frontend input-to-results and rendering time, and database execution time. Record p50, p95, and p99 where raw samples are sufficient. |
| NFR-02 | Scalability | Vary data size and concurrency according to the workload matrix. Document feasible cells, failures, environmental saturation, and any omitted cells with reasons. |
| NFR-03 | Reliability | Verify atomic rollback, repeat checkout safety, stock conservation, and absence of partial orders after induced failures and concurrent checkout. |
| NFR-04 | Maintainability | Review the component boundaries and confirm the storefront cannot directly query PostgreSQL and route handlers delegate business logic. |
| NFR-05 | Testability | Identify and run unit, integration, regression, and load checks with isolated synthetic fixtures tied to requirement IDs. |
| NFR-06 | Reproducibility | Record dependency versions, the run configuration and seed, setup and reset commands, and enough environment metadata to repeat the runs. |
| NFR-07 | Security | Review bound SQL parameters and allowlisted sort keys; reject invalid inputs and cross-user access. Keep credentials in environment-backed secrets and verify sample configuration and evidence are free of secrets. |
| NFR-08 | Observability | Correlate request IDs with safe timing spans, normalized query statistics, errors, lock and pool waits, and sampled CPU and memory. Document any unavailable measurements. |

## Later verification gates

Require all mandatory test cases to pass and confirm search, filtering, and checkout correctness before interpreting performance results. Prove a deliberately failing CI check blocks promotion and, where supported, that branch protection rejects unverified changes. Claim an improvement only when repeated measurements show a practical benefit at the agreed workload with comparable correctness and error rates. Set numerical latency targets and a minimum meaningful improvement after M4 baselines and before M5 comparisons. Each academic question needs retrievable evidence.
