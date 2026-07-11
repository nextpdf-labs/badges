# NextPDF badges

Badge endpoint JSON for the NextPDF fleet, in the
[shields.io endpoint](https://shields.io/badges/endpoint-badge) format.

Files under `badges/` are written by the fleet's CI (main-branch jobs only,
via a repository-scoped fine-grained token). Consumed by the README badge
walls and the trust pages. Human edits are not expected here.

| Path | Badge |
|---|---|
| `badges/coverage.json` | line coverage (core) |
| `badges/msi.json` | mutation score indicator (core) |
| `badges/scorecard.json` | OpenSSF Scorecard score |

Empty until the first CI publication after the public flip.
