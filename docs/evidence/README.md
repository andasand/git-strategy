# Evidence register

M1 contributes design documents and repository history. Capture links to observed artifacts here as later milestones run. Each run should identify the experiment, source SHAs, environment, seed, workload, and exact reproduction commands. Store small sanitized artifacts here and link larger GitHub artifacts with retention noted. Keep a durable summary for expiring artifacts.

| ID | Planned evidence | Status |
| --- | --- | --- |
| EV-01 | E1 upstream fault fixture, import timings, request counts, freshness checks | Pending M4–M5 |
| EV-02 | E2 interaction script, browser traces, rendering and request comparisons | Pending M4–M5 |
| EV-03 | E3 SQL and plans, search dataset manifest, ordered-result checks and comparison | Pending M4–M5 |
| EV-04 | E4 filter plans, pagination traces and correctness results | Pending M4–M5 |
| EV-05 | E5 lock and pool observations, checkout latency exports and inventory assertions | Pending M4–M5 |
| EV-06 | E6 branch graph, PRs, conflict transcript and resolution results | Pending M3 |
| EV-07 | E7 passing and failing workflow runs, artifact digest, approval and deployment smoke results | Pending M3 |
| EV-08 | Functional and security regression test results from Pytest, Vitest, and PostgreSQL integration | Pending M2–M3 |
| EV-09 | Dataset hashes and reproduction commands for workload profiles | Pending M4 |
| EV-10 | Required GitHub account/environment screenshot and final figure caption | Pending capture or confirmation |
| EV-11 | M1 design documents and branch strategy | [Requirements traceability](../requirements-traceability.md), [branch strategy](../git-strategy.md), and [CI/CD design](../ci-cd-design.md) available |

Capture only synthetic test data. Before sharing screenshots, logs, or artifacts, check for credentials and private account details unrelated to the assignment. Label self-review and solo team simulations in EV-06. Keep all pending results explicitly pending until observed.
