# Proposed CI/CD design

**Status** — M1 design. M2 adds workflow definitions and M3 exercises the promotion path.

Continuous integration (CI) validates proposed and shared changes through automated checks. Continuous delivery keeps verified artifacts ready for promotion and leaves the production decision with an authorized person. Continuous deployment automatically promotes every eligible change to production. The lab adopts continuous delivery with automatic staging verification and gated production promotion.

```mermaid
flowchart TD
    PR["Pull request to develop, main, or release branch"] --> Checks["Install dependencies, lint, type-check, and run unit tests"]
    Push["Trusted push to develop, release branch, or main"] --> Checks
    Checks --> DB["PostgreSQL integration and migration checks"]
    Checks --> Build["Build frontend and backend artifacts"]
    DB --> Gate{"All required checks pass?"}
    Build --> Gate
    Gate -->|No| Stop["Report failure and block promotion"]
    Gate -->|Yes| Verified["Record verified commit and artifact digest"]
    Verified -->|PR| Report["Report checks to the PR"]
    Verified -->|Trusted push| Stage["Deploy verified artifact to staging"]
    Stage --> Smoke{"Staging smoke passes?"}
    Smoke -->|No| Stop
    Smoke -->|Yes and eligible main tag| Approval{"Manual promotion approved?"}
    Approval -->|Yes| Prod["Deploy the identical artifact digest"]
    Prod --> ProdSmoke{"Production smoke passes?"}
    ProdSmoke -->|No| Recovery["Run release rollback or recovery procedure"]
    ProdSmoke -->|Yes| Release["Record completed release and evidence"]
```

## Triggers and jobs

| Job | Proposed behavior |
| --- | --- |
| Dependency installation | Use pinned Python and Node versions and locked dependency manifests. Key caches by platform and lock hash so fresh installs remain reproducible. |
| Backend quality | Run lint and static analysis, then Pytest unit tests without a database. |
| Frontend quality | Run lint, TypeScript type checking, and Vitest in non-watch mode. |
| PostgreSQL integration | Use a disposable PostgreSQL service with synthetic fixtures. Verify import, search and filters, rollback, duplicate checkout, and concurrent inventory behavior. |
| Migration verification | Apply all migrations to an empty PostgreSQL database and upgrade a prior released schema with fixture data when available. Verify constraints and the resulting application behavior. Validate migration ordering and document downgrade or forward-recovery steps. |
| Build verification | Build the frontend bundle and backend image or package. Check that the artifacts start against the migrated schema in a disposable environment. |
| Required status | Publish a stable, uniquely named status that fails if any required lint, analysis, test, migration, or build job fails or unexpectedly skips. PR checks receive read-only permissions and no deployment secrets. |
| Staging and smoke | Run on trusted pushes to `develop`, `release/*`, and `main` after checks pass. Deploy the verified digest and check health/readiness, catalog reads, synthetic cart and checkout, and inventory consistency. Isolate smoke-write fixtures per run. Serialize access to each shared deployment environment. |
| Release artifacts | Associate source SHA, artifact digest, migration version, test and smoke outputs, release notes, and rollback instructions with the run and release record. |
| Production promotion | On manual dispatch, require a release tag pointing to a verified `main` commit and matching recorded staging digest and smoke result. Require environment approval where supported, then deploy that digest, run smoke tests, and record the approval and outcome. |

Pin third-party actions to reviewed commit SHAs and grant minimum job permissions. Protect deployment credentials through environment-scoped secrets when supported. During the lab, use a disposable Compose staging deployment and a separately isolated production rehearsal with synthetic fixtures. If environment reviewers are unavailable, log explicit owner approval and restrict dispatch to authorized maintainers. Label rehearsal results and record which controls were actually enforced. [GitHub deployment environments](https://docs.github.com/en/actions/concepts/workflows-and-actions/deployment-environments)

For rollback, redeploy the previous verified digest if compatible with the schema, rerun smoke checks, and record timing and results. Use a tested forward migration or approved recovery for incompatible schema changes. See the [Git release procedure](git-strategy.md#release-rollback-and-hotfix). E7 proposes a failure, repair, staging, and controlled promotion demonstration. Paid infrastructure requires approval.
