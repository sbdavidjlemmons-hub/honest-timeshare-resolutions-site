Honest Timeshare Resolutions — GENERATED OUTPUT. DO NOT EDIT THESE FILES.

Everything here is emitted by scripts/build-htr-site.mjs in the honest-travel-group
repo. Hand-edits are destroyed on the next rebuild. Edit the generator instead.

Currently serving from: https://sbdavidjlemmons-hub.github.io/honest-timeshare-resolutions-site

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
