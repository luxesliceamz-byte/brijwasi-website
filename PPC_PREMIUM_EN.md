# Premium English PPC + Bid Scheduler (product main)

**Product commit:** `df93d27` on `pandeygpravin-jpg/Brijwasi-Website` `main`

## Shipped
- Bid Scheduler weekdays: Mon–Sun named chips (not M/T/W or raw 1234567)
- `app/includes/ppc_daypart.php` + API/engine heat-grid sanitize
- English-only PPC + key dashboard/connect copy; competitor brands removed from product UI
- Overview workspace map (nav, sources, KPI formulas)
- Gate: `php tests/bid_scheduler_test.php` — **41/41 PASS**

## Deploy
cPanel **Deploy HEAD** from product `main` after this lands.
