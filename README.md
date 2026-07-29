# NEXUS Inventory — backend edition

A real Node/Express + SQLite backend behind the NEXUS inventory UI. Unlike a
browser-only version, **the server is the only source of truth**: it hashes
passwords, signs sessions, and re-checks every permission on every request —
so nothing about access control can be bypassed by editing the page, opening
DevTools, or inspecting the client-side code.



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


