# P1 Warehouse — shipped on product main

Product repository: `pandeygpravin-jpg/Brijwasi-Website` @ `3565ac6`

- Hybrid MySQL → PostgreSQL ETL implemented (all P1 datasets)
- Dual-run difference reports + cutover checklist (auto_cutover=false)
- Admin UIs: warehouse_health / workers / coverage / lineage / diff / cutover / readiness
- ADOS warehouse_etl + recon agents strengthened
- **No production cutover** until live Δ≤₹0.01 demo + human approval

Deploy: cPanel Deploy HEAD on product `main`.
Add Neon `pg_secret.php` on server (see product `docs/enterprise-warehouse/09_NEON_PROVISIONING.md`).
