Honest Timeshare Resolutions — GENERATED OUTPUT. DO NOT EDIT THESE FILES.

Everything here is emitted by scripts/build-htr-site.mjs in the honest-travel-group
repo. Hand-edits are destroyed on the next rebuild. Edit the generator instead.

Currently serving from: https://honesttimeshareresolutions.com

WHEN honesttimeshareresolutions.com IS REGISTERED, do all three:
  1. .env  ->  HTR_SITE_URL=https://honesttimeshareresolutions.com
  2. Recreate the CNAME file in this folder containing exactly:
       honesttimeshareresolutions.com
     (it was deliberately removed — with it present but the domain unregistered,
      GitHub Pages 301s every visitor to a host that does not exist, which made
      the site unreachable by anyone.)
  3. GoDaddy DNS: A @ -> 185.199.108/109/110/111.153, CNAME www -> sbdavidjlemmons-hub.github.io
  Then rebuild, copy this folder into the deploy repo, push, and tick Enforce HTTPS.

Forms POST to HTR_GHL_WEBHOOK_URL (baked in at build time). Without it the form runs
in clearly-labeled demo mode and transmits nothing — it never fakes success.

Rebuild: node scripts/build-htr-site.mjs
Preview: node scripts/serve-htr-site.mjs 4322

DEPLOY NOTE (2026-08-29): The Aug 6 Pages deploy timed out because the custom
domain (CNAME honesttimeshareresolutions.com) was unregistered at deploy time.
The domain was registered later that day; this commit retriggers the deploy.
DNS still needs the GitHub Pages A records (see GODADDY-DNS-PASTE-SHEET) and
the Pages custom-domain setting verified before the site serves on the domain.
