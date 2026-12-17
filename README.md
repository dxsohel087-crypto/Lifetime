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

## Deploy with Cloudflare Workers (Git integration)
This repository uses Wrangler static assets and Worker Previews through `wrangler.jsonc`.

In Cloudflare Workers Builds, use:
1. Root directory: `/`
2. Build command: leave empty
3. Deploy command: `npx wrangler deploy`
4. Preview command: `npx wrangler preview`
5. Keep Preview builds enabled.

The Wrangler config includes `preview_urls: true` and an empty `previews` block because this site does not need separate Preview bindings or variables. The Preview command must remain `npx wrangler preview`; the `previews` block is what allows Wrangler to create branch Previews.

## Project files
- `index.html` — complete home page
- `age-calculator.html`, `birthday-calculator.html`, `days-lived-calculator.html` — calculator pages
- `about.html`, `privacy.html` — information pages
- `wrangler.jsonc` — Cloudflare Worker static-assets and Preview configuration

## Notes
- The calculator uses the visitor's device date.
- Hours lived are an estimate based on complete calendar days (24 hours per day).
- Zodiac signs are included for entertainment and are not scientific or predictive.
- No login, database, API key, paid service or framework is needed for this version.
