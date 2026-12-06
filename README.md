# KING-ABDUL GSM TOOLS
Responsive static download portal for mobile technicians.

- index.html: public download catalogue with search and category filters.
- tools.json: published metadata and download URLs.
- admin.html: browser-side catalogue editor and JSON export.

## Render static site
Branch: `king-abdul-gsm-tools`; build command: leave empty; publish directory: `.`.

## Publish new tools
Open admin.html, add listings, export tools.json, then commit the exported file to this branch. The editor is not an authenticated upload backend. Never put credentials or API tokens in browser code.

Only distribute software you are authorised to share. Device service utilities must be used with the owner's informed permission and in compliance with applicable law and publisher terms.
