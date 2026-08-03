# Sales / money accuracy fix (Sagar ~81k vs ~60k)

Shipped on product repo `pandeygpravin-jpg/Brijwasi-Website` **main** @ `dd0b41f`.

## Root cause
Pending multi-line Amazon orders were stored with `total_revenue=0`. Re-sync only backfilled single-row orders, so yesterday/today dashboard tiles undercounted vs Seller Central.

## What changed (product main)
- `OrderSync.php` — zero-rev repair (multi-line + last 3 days)
- `OrdersReportSync.php` — IST dates, refresh through yesterday, no zero overwrite
- `FinanceSync.php` — full refund charges + upsert
- `ReimbursementSync.php` — update-by-id before insert
- `amazon_metrics.php` / `finance_data.php` — reimb merge + monthly P&L without join fan-out

## Deploy
cPanel → **Deploy HEAD** from product `main`, then wait for OrderSync (or trigger sync) and re-check Sagar Today/Yesterday vs Seller Central.

## Follow-up
- Orders page day counts now use DISTINCT order_id
- Zero-rev repair limit raised to 100/run
- Product main tip: see `git -C Brijwasi-Website rev-parse --short HEAD`
