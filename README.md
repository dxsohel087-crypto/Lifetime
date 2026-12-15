# LIFETIME

**Your Life. Your Time. Your Story.**

A responsive, free age and life-time calculator built with plain HTML, CSS and JavaScript.

## Features
- Age in years, months and days
- Total days lived and estimated hours lived
- Birth weekday and zodiac sign
- Next birthday date and countdown
- English / বাংলা language switch
- Shareable result
- Mobile-friendly design
- Birth date is calculated locally in the browser; it is not sent to a server or stored by this website

## Run locally
Open `index.html` in a modern browser. No build tools or dependencies are required.

## Publish with Cloudflare Pages
1. Sign in to Cloudflare and open **Workers & Pages**.
2. Choose **Create application** → **Pages** → **Connect to Git**.
3. Select the `Lifetime` GitHub repository.
4. Set the framework preset to **None**.
5. Leave the build command empty.
6. Set the build output directory to `/` (or `.` if the dashboard requests a relative directory).
7. Deploy. Cloudflare will provide a `*.pages.dev` address.

## Project files
- `index.html` — complete website
- `privacy.html` — privacy information

## Notes
- The calculator uses the visitor's device date.
- Hours lived are an estimate based on complete calendar days (24 hours per day).
- Zodiac signs are included for entertainment and are not scientific or predictive.
- No login, database, API key, paid service or framework is needed for this version.
