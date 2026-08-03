# Enterprise Production Certification — Pointer

**Product:** `pandeygpravin-jpg/Brijwasi-Website` · `cursor/warehouse-p2-neon-aaba` @ `2ad9091`

## Brand scope (2 brands only)

Certify only **authorized + Amazon-connected + Ads-authorized**:

| Include | Skip |
|---|---|
| #8 Luxeslice | #6 V#6 — `ads_not_authorized` / ads OFF |
| #9 GABANI SAGAR HARESHBHAI | |

Helper: product `app/includes/cert_brands.php`

## Ran
- Product tests `warehouse_p2_migration_test.php` → **80 passed**
- Live public cert (pre-deploy) → NO-GO brand_count=3 (still old code counting V#6)
- After Deploy HEAD + `php api/certification_live.php` expect brand_count=2 and V#6 in `skipped_inactive`

## Shipped
- `cert_brands.php` filter wired into live cert, live_brand_cert, cutover cert, Production Command Center
- Production Command Center + Enterprise Monitoring Center
- Full cert package in product `docs/certification/enterprise_prod/`

## Cutover
`USE_PG_WAREHOUSE=OFF` — enable only after GO + human approval.
