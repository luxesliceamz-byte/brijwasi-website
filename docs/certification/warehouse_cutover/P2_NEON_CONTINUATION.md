# Enterprise Production Certification — Pointer

**Product:** `pandeygpravin-jpg/Brijwasi-Website` · `cursor/warehouse-p2-neon-aaba` @ *(see latest push)*

## Brand Certification Report

Active connected brands only:

| Include | Skip classification |
|---|---|
| #8 Luxeslice | |
| #9 GABANI SAGAR HARESHBHAI (Sagar) | |
| | #6 V#6 → **Skipped (Authorization Missing)** |

Each brand report includes: Amazon Connection, SP-API Auth, Ads Auth, last Orders/Finance/Ads/Inventory/Business Reports sync, Warehouse Status, Worker Health, Data Freshness, Sales/Finance/Ads/Inventory/Settlement differences, Reconciliation, Accuracy %, Health Score, PASS/WARN/FAIL.

**Skipped brands never fail production certification.**

## Surfaces
- UI: `/app/brand_certification_report.php`
- CLI: `php scripts/brand_certification_report.php`
- API: `api/brand_certification_report.php`
- Docs: `docs/certification/enterprise_prod/13_BRAND_CERTIFICATION_REPORT.md`

## Cutover
`USE_PG_WAREHOUSE=OFF` — enable only after GO + human approval.
