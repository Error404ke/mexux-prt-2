# NEXUS Inventory — backend edition

A real Node/Express + SQLite backend behind the NEXUS inventory UI. Unlike a
browser-only version, **the server is the only source of truth**: it hashes
passwords, signs sessions, and re-checks every permission on every request —
so nothing about access control can be bypassed by editing the page, opening
DevTools, or inspecting the client-side code.

## Roles

| Role | Can do |
|---|---|
| **Super user** | Everything. Created once, during first-run setup. Can create/remove admins and staff. **Cannot be removed by anyone, ever** — there is no route that deletes a super user. |
| **Admin** | Scan, add/edit/delete stock, reset all inventory data, add/remove **staff** logins. Cannot create or remove other admins or the super user — only the super user can do that. |
| **Staff** | Scan, add/edit stock. No access to Settings → Access & users, no data reset. |

The very first account anyone creates (the setup screen you see with an empty
database) automatically becomes the **super user** for this deployment.

## How the security actually works

- Passwords are hashed with **bcrypt** (12 salt rounds) before they ever touch
  the database — plaintext passwords are never stored, logged, or sent back
  to the browser.
- Logging in issues a **JWT session token inside an `httpOnly` cookie**. This
  means client-side JavaScript literally cannot read the token — opening
  DevTools and running `document.cookie` will not reveal it. Only the browser
  network stack can send it, and only the server can verify it.
- Every protected API route re-checks the caller's role **on the server**
  using the token's signed contents — not anything the client claims. Editing
  the page's JavaScript, or calling the API directly with `curl`/Postman,
  gets you the same 401/403 responses a real attacker would get.
- Login attempts are rate-limited (10 per 15 minutes per IP) to slow down
  password guessing, and every attempt is logged to the `login_attempts`
  table.
- `helmet` sets standard hardening HTTP headers; cookies are marked `Secure`
  automatically once `NODE_ENV=production` (requires HTTPS — see below).

**Your responsibility as the deployer:** set a strong random `JWT_SECRET` (see
`.env.example`), serve the app over **HTTPS** in production (the `Secure`
cookie flag depends on it), and don't commit your `.env` or `data.db` file.
No software can guarantee security on a server that's itself compromised,
left on plain HTTP, or given a weak/leaked `JWT_SECRET` — those are the
remaining things only you control.

## Project layout

```
nexus-inventory/
  server.js            Express app entry point
  db.js                SQLite schema + connection
  middleware/auth.js    Session verification, role checks
  routes/
    auth.js             setup / login / logout / me
    users.js            user management (admin & super-user only)
    items.js            inventory CRUD + adjust + reset
    activity.js         activity log (read-only)
    settings.js         shared UI/behaviour settings
  public/index.html     the frontend (same glassmorphic UI, now backed by the API)
  .env.example          copy to .env and fill in
```

## Running it locally

Requires Node 18+.

```bash
cd nexus-inventory
npm install
cp .env.example .env
# generate a real secret and paste it into .env as JWT_SECRET:
node -e "console.log(require('crypto').randomBytes(48).toString('hex'))"
npm start
```

Then open `http://localhost:3000`. The first screen you see will let you
create the super user account. The SQLite database file (`data.db`) is
created automatically on first run.

## Deploying it for real

Any host that runs a persistent Node process works — a few common options:

**Render / Railway / Fly.io (simplest)**
1. Push this folder to a GitHub repo (it already has a `.gitignore` excluding
   `.env`, `node_modules`, and `data.db`).
2. Create a new Web Service pointing at the repo, build command `npm install`,
   start command `npm start`.
3. Set environment variables in the host's dashboard: `JWT_SECRET` (long
   random string), `NODE_ENV=production`, `JWT_EXPIRES_IN=12h`.
4. Make sure the disk that holds `data.db` is **persistent** — some platforms
   wipe local disk on every redeploy. If yours does, attach a persistent
   volume/disk and set `DB_PATH` to a path on it.
5. The platform's own HTTPS/load balancer covers the "serve over HTTPS"
   requirement — you don't need to add TLS yourself.

**Your own VPS**
1. Install Node 18+, copy this folder over, `npm install --production`.
2. Put `.env` on the server (never in git) with a real `JWT_SECRET` and
   `NODE_ENV=production`.
3. Run it under a process manager, e.g. `pm2 start server.js --name nexus`.
4. Put Nginx (or Caddy) in front as a reverse proxy with a free Let's Encrypt
   certificate, forwarding to `127.0.0.1:3000`. This is what actually makes
   `NODE_ENV=production`'s `Secure` cookies work — the browser will only send
   them over that HTTPS connection.

## Backing up your data

Everything lives in one file: `data.db` (plus `data.db-wal` /
`data.db-shm` while the server is running). Stop the server and copy those
files to back up or migrate the whole inventory, including all logins.
# mexux-prt-2
