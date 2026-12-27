# NETRUNNER.OS

Retro desktop professional portfolio | v1.0.0

Information Security, IT Infrastructure and GRC.

Local: http://localhost/netrunner-os/ (XAMPP).
Production target: https://netrunner-sec.github.io/

Static HTML, CSS and JavaScript. No server-side dependencies.
The terminal and filesystem are simulations. Preferences are stored locally.

## Deployment
Create the public repository `netrunner-sec.github.io`, copy the reviewed site files, and push to `main`. In Settings > Pages choose GitHub Actions. The workflow publishes only index.html, main.css, main.js, robots.txt, sitemap.xml and .nojekyll. A reviewed public resume may be added explicitly to the workflow later. Do not commit secrets, private documents or backups.

## Security
CSP via meta tag; inline styles are permitted for window management. No claim of independent penetration testing.

## Release
v1.0.0 candidate; production publication and browser verification pending.
