# Invoice mail + admin sync bar

Product repo: `pandeygpravin-jpg/Brijwasi-Website`  
Product commit: `89cbab2` on `main`  
Feature branch: `cursor/invoice-mail-sync-aaba`

## Changes
- Admin All Brands sync bar no longer stuck on “Checking sync status…”
- Brand payment invoices: record payment → email HTML invoice to brand
- Onboarding/welcome mail helper + resend; password-reset `$brand` bug fixed
- Send Update (Email/Both) now uses SMTP via `portal_mail`

## Deploy
cPanel → Deploy HEAD from product `main` @ `89cbab2`
