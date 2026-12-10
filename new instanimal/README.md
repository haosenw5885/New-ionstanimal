# Instanimals

A responsive pet adoption and fostering website with text-first pet profiles, personality tags, match notes, search, animal and size filters, sorting, and saved favorites. It also includes nearby shelter search, foster applications, account flows, and an animal food guide.

## Project layout

- `frontend/` — editable HTML, CSS, browser JavaScript, and pet detail images.
- `backend/src/index.js` — Cloudflare Worker API and self-contained site runtime.
- `backend/drizzle/` — D1 database schema and migration metadata.
- `scripts/` — deployment artifact build and validation helpers.
- `.openai/hosting.json` — hosting and database binding configuration.

The Worker embeds the browser assets for deployment. When changing files in `frontend/`, update the matching embedded asset contents in `backend/src/index.js` before building.

## Build and validate

```sh
bash scripts/build.sh
node scripts/validate-artifact.mjs
```

## Email verification

Registration uses Resend's email API. Set `RESEND_API_KEY` as a production secret and `EMAIL_FROM` to a sender verified with Resend in the hosting environment. Never put the API key in this repository or browser code.
