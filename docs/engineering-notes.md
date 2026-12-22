# Multi-Cloud FinOps — engineering design

![Reference architecture](engineering-architecture.svg)

## Design and scope

The local CLI normalizes synthetic cost entries into owner/month/currency totals and evaluates budget limits.

## Security boundaries

Unknown ownership is flagged UNALLOCATED. Currency balances are not converted or aggregated across currencies.

No actual cloud billing credentials, spending actions or savings claims are included.

## Verification and failure behavior

Unit tests validate aggregation, non-finite numbers and budget-only records.

Review the README and CI results for reproducible commands. Do not present a passing static or mock test as evidence of production deployment or live control effectiveness.

## Production evolution

Add read-only export ingestion, amortization reconciliation, tag governance, anomaly detection and an approved dashboard.
