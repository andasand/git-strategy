# ADR-004 — Simplified Gitflow and continuous delivery

**Status** — Accepted for M1 design.

Use `main` for stable releases, `develop` for integration, and short-lived feature, release, and hotfix branches. Use GitHub Actions to validate changes and promote one verified artifact digest through staging and an approved production rehearsal. Prefer disposable Compose environments for initial verification.

Gitflow provides observable branch and release paths for the assignment. It adds maintenance for a small team and makes delayed merges riskier. GitHub Flow and trunk-based development are alternatives when release stabilization or teaching objectives do not require the extra branches.

Runner-hosted rehearsal demonstrates deployment and rollback controls without a persistent service. Hosted staging would add realistic operations along with cost, credentials, and ongoing ownership. Continuous deployment would shorten release lead time while removing the manual production gate chosen for this lab.
