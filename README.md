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
This repository is configured as a static-assets Worker using `wrangler.jsonc`.

In the Cloudflare Worker Git build settings, use:
1. Root directory: `/`
2. Build command: leave empty
3. Deploy command: `npx wrangler deploy`
4. Do not use `npx wrangler preview` as the deployment command. It is a preview command and requires preview configuration.

Wrangler publishes the repository's static files from the configured assets directory. A successful preview-branch build should create the branch-specific Worker URL; production deployment should only be triggered from the production branch after review.

## Project files
- `index.html` — complete home page
- `age-calculator.html`, `birthday-calculator.html`, `days-lived-calculator.html` — calculator pages
- `about.html`, `privacy.html` — information pages
- `wrangler.jsonc` — Cloudflare Worker static-assets configuration

## Notes
- The calculator uses the visitor's device date.
- Hours lived are an estimate based on complete calendar days (24 hours per day).
- Zodiac signs are included for entertainment and are not scientific or predictive.
- No login, database, API key, paid service or framework is needed for this version.
