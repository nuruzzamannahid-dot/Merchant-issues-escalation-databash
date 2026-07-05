# CarryBee Issue Escalation — Form + Dashboard (connected via Turso)

One backend, one database. The form saves an issue; the dashboard reads it —
no more Google Sheets CSV publishing, Apps Script, or sync-lag workarounds.

## What's in here

```
server.js          Express backend (API + serves the two HTML pages)
public/form.html   Issue Escalation Form → POSTs to /api/issues
public/dashboard.html   Issue Tracker dashboard → reads/writes /api/issues
package.json
render.yaml         One-click Render deploy config
.env.example        Copy to .env for local testing
```

## 1. Create your free Turso database

Install the CLI (if you don't have it) and run:

```bash
curl -sSfL https://get.tur.so/install.sh | bash
turso auth login
turso db create carrybee-issues
turso db show carrybee-issues        # copy the "URL" — starts with libsql://
turso db tokens create carrybee-issues   # copy the token
```

## 2. Local testing (optional)

```bash
npm install
cp .env.example .env
# paste your TURSO_DATABASE_URL and TURSO_AUTH_TOKEN into .env
node server.js
```

- Dashboard: http://localhost:3000/
- Form: http://localhost:3000/form

If you skip the Turso credentials, the server falls back to a local SQLite
file (`local.db`) so you can still test everything locally.

## 3. Deploy to Render

1. Push this folder to a GitHub repo.
2. In Render, "New +" → "Blueprint" → point at the repo (uses `render.yaml`).
3. When prompted, paste in `TURSO_DATABASE_URL` and `TURSO_AUTH_TOKEN`.
4. Once deployed, you'll get a URL like `https://carrybee-app.onrender.com`.

## 4. Point the two pages at your deployed backend

Both `public/form.html` and `public/dashboard.html` have this near the top of
their `<script>`:

```js
const API_BASE_URL = "https://carrybee-app.onrender.com";
```

Change it to your actual Render URL, then redeploy (or just re-upload the
files if you're hosting them separately from the backend).

Since the server also serves these files itself (`/` = dashboard, `/form` =
form), you don't strictly need to host them anywhere else — just share your
Render URL and `your-url.onrender.com/form` directly.

## API reference

| Method | Path                        | Purpose                          |
|--------|-----------------------------|-----------------------------------|
| GET    | `/api/issues`               | List all issues (dashboard reads this) |
| POST   | `/api/issues`               | Create an issue (form + "Raise Issue") |
| PATCH  | `/api/issues/:id/status`    | Update status (Open/In Progress/Resolved) |
| PATCH  | `/api/issues/:id/remarks`   | Update remarks field |
| GET    | `/api/health`               | Health check |

`POST /api/issues` body:
```json
{
  "consignmentId": "CB-2024-001234",
  "merchantName": "Your Business",
  "issueTag": "Delivery Delay",
  "issueDetails": "Describe the issue..."
}
```

## What changed from the old setup

- **Form**: dropped the Google Apps Script Sheet write; now POSTs straight to
  your backend. Telegram alerts are untouched.
- **Dashboard**: dropped the published-CSV fetch, Apps Script write-back, and
  the `localStorage` "pending status" hack (that existed only to paper over
  Google Sheets' publish-to-web sync lag — a real database doesn't have that
  problem, so status updates now reflect instantly).
- Ticket IDs (`CB-MMDD-00001`) are now generated server-side from the
  database row ID, so they stay stable instead of being recalculated from
  row position every time the sheet reloaded.

## Notes on security

This mirrors the security level of your original Apps Script setup (open
write endpoint, no auth) — fine for an internal tool behind a private link,
but if this ever needs to be locked down, the easiest next step is adding a
shared API key header check in `server.js`.
