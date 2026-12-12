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

## Auto-sort

With **Auto-sort** on, each item goes into Sayur, Daging & Ikan, Kering & Barang or Lain-lain by name.
The word list covers about 1,200 Malay and English grocery words, checked against real product names from Lotus's and Jaya Grocer and the government's PriceCatcher item list (KPDN, data.gov.my) (gula, rempah, tepung, susu, mi, tin goods,
fish and seafood, fruit, toiletries, cleaning, pet food).

- Whole words only, so "oil" does not catch "foil". Plurals and -an forms count (eggs, sayuran).
- Some words decide the section on their own: "sos tiram" and "jus oren" go to Kering & Barang,
  "makanan kucing ikan" goes to Lain-lain. Household and personal-care words beat food words, so "lilin serai" (a candle) and "sabun limau" go to Lain-lain.
- A wrong guess fixed with **Edit → ⇄**, or an item added with a section chip picked, is remembered
  on that phone. Quantities are ignored, so "ikan bilis 2 pek" and "ikan bilis" count as the same item.

## In the store

- Ticked items fold into a "✓ 3 done" row under each section (tap it to show them).
- Removing an item, removing checked items or clearing the list shows an Undo bar for 5 seconds.
- The screen stays on while the list is open (on browsers that support it).
- Paste a list, Uncheck all, Remove checked items and Clear whole list are in the ⋯ menu.

## Look

Pandan green throughout. Section headings show how many items are still left (e.g. "SAYUR · 5",
or a tick when done).
