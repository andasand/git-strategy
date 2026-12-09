# Requirements traceability

Every acceptance check is planned. See the [academic questions](assignment-requirements.md) for question IDs. The [project requirements](project-requirements.md) give complete acceptance criteria and the [evidence register](evidence/README.md) defines artifact IDs. E1–E7 are specified in the [experiment protocols](experimental-methodology.md).

| Academic question | Requirement | Implementation component | Experiment or verification | Acceptance check | Evidence |
| --- | --- | --- | --- | --- | --- |
| AQ-01 | Branching strategy | `main`, `develop`, feature, release, and hotfix branches | E6, branch and release walkthrough | Independent feature changes target develop. Release and hotfix changes reach the defined branches with traceable history. | EV-06 |
| AQ-02 | FR-14, NFR-05 | GitHub Actions and deployment jobs | E7, build and smoke checks | Valid PR passes all jobs. Staging runs the verified digest and production promotion requires documented approval. | EV-07 |
| AQ-03 | FR-14, NFR-04, NFR-05 | Branching, PR reviews, regression tests | E6 and E7 | Record independent edits, a controlled conflict, resolution, and a detected regression. Compare conflict timing, resolution effort, and quality outcomes. | EV-06, EV-07 |
| AQ-04 | FR-05, FR-06, FR-08, NFR-01 | Search SQL, filter SQL, checkout service | E3–E5 diagnosis | Show observed plan, row, buffer, or wait evidence for suspected causes and document alternatives when a cause is unsupported. | EV-03, EV-04, EV-05 |
| AQ-05 | FR-11, FR-13, NFR-08 | Application timing, PostgreSQL statistics, lock and pool instrumentation | E1–E5 diagnosis | Correlate slow operations with timing spans, query statistics, execution plans, browser profiles, or blocking observations as applicable. | EV-01, EV-02, EV-03, EV-04, EV-05 |
| AQ-06 | FR-05, FR-06, FR-08, FR-09, FR-13, NFR-01, NFR-02, NFR-03, NFR-06 | Catalog SQL and checkout transaction | E3–E5 performance and correctness | Repeat paired workloads at feasible load levels and compare the recorded metrics. Require equivalent results and transactional guarantees. | EV-03, EV-04, EV-05 |
| AQ-05 | FR-01, FR-02, FR-03 | Upstream adapter, ingestion, PostgreSQL | E1, import integration | Retrieve seeded pages, validate transforms and bad records, and re-import without duplicating records or restoring sold stock. | EV-01, EV-08 |
| AQ-05 | FR-04 | Storefront and catalog API | E2, UI and API tests | Verify stable bounded pages, supported sorts, product details, and unknown product behavior. | EV-02, EV-08 |
| AQ-06 | FR-07, FR-10 | Cart API and order history | E5, cart and history integration | Verify mutation, user isolation, correct order snapshots, and stable order history. | EV-05, EV-08 |
| AQ-06 | FR-12, NFR-06 | Generator and run manifests | E1–E5 repeatability checks | Match hashes of deterministic fixtures and reproduce a run from documented inputs. | EV-03, EV-09 |
| AQ-02 | NFR-07 | SQL access, request validation, session ownership, CI secrets | E7, security review and regression | Verify SQL binding, sort allowlists, invalid input rejection, actor isolation, and sanitized deployment logs and fixtures. | EV-07, EV-08 |
