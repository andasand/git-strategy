# Project engineering instructions

## Milestone scope

- Use [the roadmap](docs/roadmap.md) to determine the active milestone. M1 delivers Markdown and directory placeholders. Obtain the project owner's approval before starting M2.
- Use synthetic products and users exclusively. Keep employer data, customer data, credentials, and actual payment transactions out of the project. Obtain approval before provisioning paid infrastructure.
- Follow the [Git strategy](docs/git-strategy.md). Preserve history on shared branches, make focused commits, and keep experimental changes separate from behavior changes.

## Implementation and verification

- Preserve the React presentation, FastAPI application, and PostgreSQL persistence boundaries. Keep application logic and parameterized SQL independently testable. Use environment configuration and managed secrets.
- Map changes to requirement IDs and verify their acceptance criteria. Include unit, PostgreSQL integration, regression, and load checks as appropriate to the change. Update the traceability matrix when evidence or acceptance criteria change.
- Preserve checkout atomicity and inventory invariants. Use versioned migrations and test schema changes against fresh and existing synthetic databases.
- Pin toolchain and dependency versions and document reproducible setup, seed and run commands once implemented.
- Capture a correctness-checked baseline before implementing optimizations. Record commit IDs, environment, seed, workload, methodology, raw outputs, and limitations. Mark unrun experiments pending and distinguish simulated team activities from observed events.
- Review the complete diff and verify changed Markdown links, Mermaid diagrams, and requirement IDs. Keep evidence free of secrets and personal information.
