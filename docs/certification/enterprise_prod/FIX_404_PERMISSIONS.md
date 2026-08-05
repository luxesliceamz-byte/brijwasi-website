# Live 404 after deploy — permission fix

## Symptom
- `https://brijwasiretail.online/` shows LiteSpeed **directory listing**
- `/index.php`, `/app/login.php`, assets → **404**
- Files are present on disk (listed in autoindex)

## Cause
After deploy, `.htaccess` / files were not readable by LiteSpeed (classic shared-hosting permission issue).

## Immediate fix (cPanel Terminal)
```bash
cd ~/public_html && chmod 755 . && find . -type d -exec chmod 755 {} + && find . -type f -exec chmod 644 {} + && chmod 644 .htaccess
```

## Code fix (product repo)
Branch/PR on `pandeygpravin-jpg/Brijwasi-Website`: `cursor/fix-404-perms-aaba`
- `.cpanel.yml` runs chmod after copy
- `scripts/emergency_deploy_once.php` same
- `scripts/fix_public_html_perms.sh` one-shot
