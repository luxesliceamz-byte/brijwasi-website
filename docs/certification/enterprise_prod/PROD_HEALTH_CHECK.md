# Prod health check (agent-readable after Deploy HEAD)

## Aap kya karo
1. cPanel → Git Version Control → **Deploy HEAD** (branch `main`)
2. Agent ko bolo: "deployed"

## Agent kya check karega
```
https://brijwasiretail.online/api/prod_health.json
https://brijwasiretail.online/api/prod_health.php?key=BrijwasiHealth2026
https://brijwasiretail.online/app/login.php
```

Deploy automatically:
- fixes 755/644 permissions (404 fix)
- writes MySQL + Neon + brand counts JSON (no passwords)

Product commit: `fb666e8` on `pandeygpravin-jpg/Brijwasi-Website` main.
