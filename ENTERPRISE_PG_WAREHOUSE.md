# Enterprise PG Warehouse (product 733670b)

Hybrid locked: MySQL operational RAW → ETL → PostgreSQL warehouse (+ Timescale).
Docs: `docs/enterprise-warehouse/` · SQL: `sql/postgres/`
Flags default OFF — no production cutover. Contract tests 56/56.
Next: provision managed PG, then P1 ETL Orders/Finance/Ads.
