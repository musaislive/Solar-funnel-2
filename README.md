
# Solar Funnel (Chicago) — GitHub Ready

## Files
- `index.html` — Landing page
- `electric_bill_blurred.jpeg` — Hero image
- `solar_leads_template.csv` — Google Sheets template
- `README.md` — Instructions

## Deploy on Netlify
1. Create a repo on GitHub, upload all files to the repo root.
2. In Netlify, import the repo from GitHub.
3. Leave build settings empty, publish directory `/`.
4. Deploy.

## Connect Form to Google Sheets
1. Import `solar_leads_template.csv` to Google Sheets.
2. Create Zapier webhook to catch form submissions.
3. Map form fields to sheet columns.
4. Replace webhook URL in `index.html`.
