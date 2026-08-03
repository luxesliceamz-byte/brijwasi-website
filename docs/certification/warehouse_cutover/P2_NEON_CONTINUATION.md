# P2 Neon Continuation — Product Branch Pointer

**Product repo:** `pandeygpravin-jpg/Brijwasi-Website`  
**Branch:** `cursor/warehouse-p2-neon-aaba`  
**Tip:** `50b7cbe` — feat(p2): finish Priority A/C engine routing + Data Lineage Explorer

## Status

- Neon connected; 9 warehouse schemas applied
- `USE_PG_WAREHOUSE=OFF`, `WAREHOUSE_ENFORCE=OFF` (no auto cutover)
- Priority A/B/C headline KPIs routed through central engines
- Data Lineage Explorer wired (click KPI → Amazon→Worker→RAW→Warehouse→Engine→API→Dashboard)
- Final cert package: `docs/certification/warehouse_cutover/p2_final/` on product branch
- **GO/NO-GO: NO-GO** until production dual-run + ₹0.01 + Playwright

## Production operators

```bash
# On cPanel after Deploy HEAD of product main (once merged)
php scripts/p2_final_cert.php
php scripts/warehouse_cutover_cert.php
```

Rotate Neon password if exposed in setup screenshots.
