# P2 Neon Continuation — Product Branch Pointer

**Product repo:** `pandeygpravin-jpg/Brijwasi-Website`  
**Branch:** `cursor/warehouse-p2-neon-aaba`  
**Tip:** `c387eac` — feat(cert): entity-grid engine migration + Enterprise Monitoring Center

## Status

- Remaining MySQL KPI reads (static inventory): **0** (A/B/C unmigrated=0, partial=0)
- Enterprise Monitoring Center: `/app/enterprise_monitoring.php`
- Cert package: `docs/certification/enterprise_prod/`
- **Decision: NO-GO** until production dual-run Δ ≤ ₹0.01 + Playwright/export/security + human approval
- `USE_PG_WAREHOUSE=OFF`, `WAREHOUSE_ENFORCE=OFF`

## Production operators

```bash
php scripts/enterprise_prod_cert.php
php scripts/warehouse_cutover_cert.php
# UI: /app/enterprise_monitoring.php
```
