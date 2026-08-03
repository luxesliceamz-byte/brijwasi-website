# Enterprise Production Certification — Pointer

**Product:** `pandeygpravin-jpg/Brijwasi-Website` · `cursor/warehouse-p2-neon-aaba` @ `b86f85a`

## Ran
- `php scripts/enterprise_prod_cert.php` → NO-GO
- `php scripts/warehouse_cutover_cert.php` → NO-GO (MySQL closed on agent; soft-fail)
- Live public cert `brijwasiretail.online/api/cert_live_status.json` → NO-GO (1 fail: V#6 advertising worker stale)
- Browser smoke: 27/31 HTTP alive; new Command Center/Monitoring URLs 404 until Deploy HEAD

## Shipped
- Production Command Center `/app/production_command_center.php`
- Enterprise Monitoring Center
- `scripts/live_brand_cert.php`, `scripts/browser_qa_smoke.php`

## Cutover
`USE_PG_WAREHOUSE=OFF` — enable only after GO + human approval.
