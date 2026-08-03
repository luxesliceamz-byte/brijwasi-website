# Data / Ads / Finance QC fix

Product repo `pandeygpravin-jpg/Brijwasi-Website` **main** @ `2917bf2`.

## Fixes in this tip
1. **Finance Payment Report** — Product sales split into **FBA** + **non-FBA** (was all labeled non-FBA)
2. **Dashboard Amazon Fees ₹0** on yesterday — fallback to txn_date / order fee columns
3. **Optimizer bid change** — ASIN/entity lookup hardened (synced entities miss)
4. **Ads Control campaign name** — resolve via ad-group parent; label `Ad group:`
5. EasyShip no longer counted inside FBA fees

## Deploy
Namecheap → GO TO CPANEL → Git → Brijwasi-Website → **Deploy HEAD** (`2917bf2`).
Then Sync Ads Now once, then retest Optimizer Adjust bid.
