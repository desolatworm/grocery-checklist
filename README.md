# Grocery Checklist — Render deploy

Single-page checklist. No database: your list is saved in the browser's
localStorage on the phone that opens it.

## Files
- `index.html` — the whole app, self-contained (fonts and scripts inlined, works offline once loaded)
- `server.js` — tiny Node server, serves index.html on every path, plus `/healthz`
- `package.json` — start script
- `render.yaml` — optional blueprint

## Option A — Static Site (recommended)
Static sites on Render never sleep, so no keep-alive ping is needed.

1. Push this `deploy/` folder to a GitHub repo.
2. Render dashboard → **New** → **Static Site** → pick the repo.
3. Build command: leave empty. Publish directory: `.` (or `deploy` if you pushed the whole project).
4. Deploy, then open the URL on your phone.

## Option B — Web Service (Node)
Use this if you prefer a web service.

1. Render → **New** → **Web Service** → pick the repo, runtime **Node**.
2. Build command: leave empty (no dependencies). Start command: `node server.js`.
3. Health check path: `/healthz`.
4. Deploy.

### Keep-alive ping (free web service only)
Free web services spin down after ~15 minutes idle and take ~30s to wake.
To keep it warm, ping the health endpoint every 10 minutes:

- **cron-job.org** (free): new cronjob → URL `https://YOUR-APP.onrender.com/healthz`, schedule every 10 minutes.
- or Render **Cron Job** service: schedule `*/10 * * * *`, command
  `curl -fsS https://YOUR-APP.onrender.com/healthz`

Note: keep-alive pinging burns free instance hours. If you only shop weekly,
a 30s cold start is usually fine — or just use Option A.

## On your phone
Open the URL in Chrome/Safari → menu → **Add to Home screen**. It then opens
full-screen like an app, and the list persists between trips.

Tap an item to cross it out, tap again to uncross. **Edit** in the header shows
reorder (↑ ↓) and delete (✕) controls. **Paste a list** takes one item per line
straight from WhatsApp or Keep.
