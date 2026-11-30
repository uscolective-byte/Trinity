# AGENTS.md

Notes for working in this repository on Base44.

## What this is

A single Cloudflare Worker (`src/index.js`) that serves both the JSON API
(`/api/status`) and the whole HTML dashboard (inline template string, Tailwind
via CDN). There is no build step and no framework.

## Running it here

- `docker compose -f docker-compose.base44.yml up -d` starts `wrangler dev` on
  host port 3000 from the bind-mounted source.
- `npm install` runs on every container start (node_modules is not baked in and
  is gitignored), so the first boot takes ~30s.
- Edits in `src/index.js` are picked up by wrangler's live reload; if the page
  does not update, `docker compose -f docker-compose.base44.yml restart web`.
- Health check: `curl http://localhost:3000/api/status` returns
  `{"status":"ONLINE", ...}`.

## Quirks

- `wrangler.toml` pins `compatibility_date = "2026-08-31"`, newer than the
  runtime bundled with wrangler 3; the dev server logs a warning and falls back
  to `2025-07-18`. Harmless locally.
- Wrangler 3 is installed from `package.json`; the log nags about wrangler 4.
- There are no tests or linters in the repo. `npm test` in the GitHub workflow
  fails because no test script exists.
- The app reads no environment variables today. The Gemini integration
  described in the README is not implemented yet.
