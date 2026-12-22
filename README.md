# Multi-Cloud FinOps Allocation & Budget Monitor

![Multi-Cloud FinOps — reference architecture](docs/engineering-architecture.svg)

[Engineering design notes](docs/engineering-notes.md) · [Repository files](https://github.com/yeshpal-devops/multi-cloud-finops-automation)

**Portfolio reference lab · standalone repository · sandbox only**

Normalize synthetic Azure/AWS/GCP cost records into a monthly owner and currency summary. Decimal arithmetic avoids floating-point drift; currencies remain separate. Unknown ownership is assigned UNALLOCATED. The report flags budget overruns without claiming savings or converting exchange rates.

```bash
python -m unittest -v
python finops.py sample-costs.csv sample-budgets.json
```

Input: CSV with date (YYYY-MM-DD), cloud, owner, currency (3-letter ISO-style code), cost. Budgets: JSON array containing month, owner, currency and limit. Negative entries can represent credits; accounting conventions must be agreed before actual usage. No real billing, vendor credentials, accounts, or spending actions.

Next: ingestion using approved Azure Cost Management exports and equivalent cloud exports, tags/allocation policies, amortized-cost reconciliation, anomaly detection, dashboard and documented alert ownership.

## Engineering scope

**Problem addressed:** Cost allocation and budget governance.

**Technical flow:** Synthetic CSV + budgets → normalized costs → owner/currency totals → budget findings.

**Verification target:** Verify decimal aggregation, unallocated ownership and independent currencies.

## Repository layout

- `docs/engineering-architecture.svg` — architecture visual.
- `docs/engineering-notes.md` — design, boundaries and verification.
- `finops.py`
- `sample-budgets.json`
- `sample-costs.csv`
- `test_finops.py`
- `.github/workflows/verify.yml` — validation-only CI, no cloud credentials or deployment.
- `SECURITY.md` — safe use and reporting guidance.

## Reproduce the checks

From the repository root:

```bash
python -m unittest -v
```

The CI workflow is intended to run the same validation on pushes and pull requests. A configured workflow is not evidence of a successful run. See the Actions tab for actual results. These files are portfolio lab material, not a claim of customer delivery, certification, or production experience.
