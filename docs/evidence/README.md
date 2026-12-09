# Evidence register

Record experiment evidence with source SHAs, environment, seed, workload, and reproduction commands. Store small sanitized artifacts here and link larger GitHub artifacts with retention information.

| ID | Evidence | Status |
| --- | --- | --- |
| EV-01 | E1 upstream timings and comparison | Optional after M2 |
| EV-02 | E2 browser performance traces | Optional after M2 |
| EV-03 | E3 search query plans and paired results | Pending M4–M5 |
| EV-04 | E4 filter plans and paging comparisons | Pending M4–M5 |
| EV-05 | E5 checkout latency, lock observations, and integrity assertions | Pending M4–M5 |
| EV-06 | E6 fork PR, maintainer review, and controlled conflict evidence | Pending M3 |
| EV-07 | E7 passing and failing Actions checks and deployment smoke | See passing-run status in M2; failure exercise pending M3 |
| EV-08 | Functional regression tests | See M2 evidence |
| EV-09 | Experimental dataset manifests and reproduction commands | Initial seed commands in README; comparison manifests pending |
| EV-10 | Required GitHub account/environment screenshot and final figure caption | Pending capture or confirmation |
| EV-11 | M1 documentation and branch strategy | Available in M1 Git history |
| EV-12 | M2 tests, build, browser and smoke checks, and maintainer PR | [M2 evidence](m2/README.md) |

Use only synthetic fixtures and disclose that the M3 maintainer and contributor accounts have the same owner.
