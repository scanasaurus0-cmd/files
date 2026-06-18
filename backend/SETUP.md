# Scanasaurus Backend — Setup & Operations Runbook

This is the step-by-step guide for whoever stands up the server. It takes you from a
bare machine to a running, secured FastAPI + PostgreSQL backend that serves the
Scanasaurus site and its API from one origin.

> **TL;DR:** install Python + PostgreSQL → create a DB and a least-privilege role →
> fill in `.env` → `alembic upgrade head` → `python -m app.seed` → run with uvicorn.

Contents:
1. [Prerequisites](#1-prerequisites)
2. [Repository layout](#2-repository-layout)
3. [Provision PostgreSQL](#3-provision-postgresql)
4. [Python environment](#4-python-environment)
5. [Configure `.env`](#5-configure-env)
6. [Create schema and seed](#6-create-schema-and-seed)
7. [Run the server](#7-run-the-server)
8. [Verify](#8-verify)
9. [Production hardening](#9-production-hardening)
10. [Backups and maintenance](#10-backups-and-maintenance)
11. [Troubleshooting](#11-troubleshooting)
12. [Schema changes / migrations](#12-schema-changes--migrations)

---

## 1. Prerequisites

| Component   | Version            | Notes                                              |
|-------------|--------------------|----------------------------------------------------|
| Python      | 3.10+              | 3.11 / 3.12 also fine                              |
| PostgreSQL  | 14+ (tested on 18) | Local server on the same host as the site         |
| Git         | any                | To clone the repo                                  |

The site is designed to live **on the same device** as the database, reachable at a
single local origin (default `http://localhost:8000`).

---

## 2. Repository layout

```
files/
  backend/
    app/                 FastAPI application package
      main.py            app factory: security headers, rate limiting, routers, static mount
      config.py          settings from .env (refuses to boot with a weak SECRET_KEY)
      database.py        SQLAlchemy engine + session
      models.py          User, Project, QuoteSubmission, Session, AuditLog
      schemas.py         request/response validation
      security.py        Argon2id hashing, tokens, IP hashing
      dependencies.py    DB session, auth + CSRF guards
      routers/           auth.py, projects.py, quotes.py
      seed.py            creates first admin + default project
    alembic/             database migrations
    requirements.txt
    .env.example         template — copy to .env
    provision.sql        one-time DB/role creation (generated; gitignored)
    README.md            overview + security summary
    SETUP.md             this file
    API.md               HTTP API reference
  frontend/              the static site, served by the backend at /
```

---

## 3. Provision PostgreSQL

Create a dedicated database and a **non-superuser** role that owns it. Do this once,
as the `postgres` superuser.

### Option A — use the provided script

From `backend/`, create `provision.sql` from the committed template and set the role
password (the same value you'll put in `DATABASE_URL` in step 5):

```bash
cp provision.sql.example provision.sql      # Windows: Copy-Item provision.sql.example provision.sql
# edit provision.sql: replace CHOOSE_A_STRONG_PASSWORD with your strong password
```

Then run it as the superuser (it prompts for the postgres password; idempotent):

```bash
psql -U postgres -h localhost -v ON_ERROR_STOP=1 -f provision.sql
# Windows: & "C:\Program Files\PostgreSQL\18\bin\psql.exe" -U postgres -h localhost -v ON_ERROR_STOP=1 -f provision.sql
```

> **Important:** the role password in `provision.sql` must match `DATABASE_URL` in
> `.env`. `provision.sql` is gitignored because it holds a credential; never reuse a
> password from another environment.

### Option B — run the SQL by hand (any platform)

```sql
-- connect as superuser:  psql -U postgres -h localhost
CREATE ROLE scanasaurus_app LOGIN PASSWORD 'CHOOSE_A_STRONG_PASSWORD';
CREATE DATABASE scanasaurus OWNER scanasaurus_app;

\connect scanasaurus
REVOKE ALL ON SCHEMA public FROM PUBLIC;     -- least privilege
GRANT ALL ON SCHEMA public TO scanasaurus_app;
```

### Lock down the database

- **`pg_hba.conf`** — use `scram-sha-256` (the default on modern installs) for local
  and host connections; never `trust`.
- **`postgresql.conf`** — keep `listen_addresses = 'localhost'` so the database is not
  reachable from the network. Only widen this if the app runs on a different host, and
  then restrict by `pg_hba.conf` + firewall.

---

## 4. Python environment

From `backend/`:

**Windows (PowerShell)**
```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

**Linux / macOS**
```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

---

## 5. Configure `.env`

Copy the template and fill it in. **Generate fresh secrets on each new machine.**

```bash
cp .env.example .env                                   # Windows: Copy-Item .env.example .env
python -c "import secrets; print(secrets.token_hex(32))"   # value for SECRET_KEY
```

Edit `.env`:

| Variable                  | Required | What to set                                                                 |
|---------------------------|----------|-----------------------------------------------------------------------------|
| `SECRET_KEY`              | ✅       | The generated 64-char hex. App refuses to start if missing/short.           |
| `ENVIRONMENT`            |          | `development` or `production`. Production disables API docs, enables HSTS.   |
| `DATABASE_URL`           | ✅       | `postgresql+psycopg://scanasaurus_app:THE_ROLE_PASSWORD@localhost:5432/scanasaurus` |
| `COOKIE_SECURE`          |          | `true` (recommended). See note below.                                       |
| `SESSION_IDLE_MINUTES`   |          | Idle timeout (default 30).                                                   |
| `SESSION_ABSOLUTE_HOURS` |          | Absolute session lifetime (default 12).                                     |
| `MAX_LOGIN_ATTEMPTS`     |          | Failed logins before lockout (default 5).                                    |
| `LOCKOUT_MINUTES`        |          | Lockout duration (default 5).                                                |
| `MIN_PASSWORD_LENGTH`    |          | Minimum admin password length (default 12).                                  |
| `ADMIN_USERNAME`         |          | First admin login name (default `admin`).                                    |
| `ADMIN_PASSWORD`         | ✅ (seed)| First admin password, ≥ `MIN_PASSWORD_LENGTH`. Used only by the seed step.   |
| `DEFAULT_PROJECT_*`      |          | Seed project shown in the gallery. Leave the code blank to skip.             |
| `LOGIN_RATE_LIMIT`       |          | slowapi syntax, default `10/minute`.                                         |
| `QUOTE_RATE_LIMIT`       |          | slowapi syntax, default `5/minute`.                                          |

**`COOKIE_SECURE` note:** keep it `true`. Browsers accept `Secure` cookies on
`http://localhost`, so local HTTP works. Only set it to `false` if you must serve over
plain HTTP on a non-localhost hostname during testing (not for production).

`.env` is gitignored. Never commit it.

---

## 6. Create schema and seed

From `backend/`, with the venv active and `.env` filled in:

```bash
alembic upgrade head      # creates all tables
python -m app.seed        # creates the first admin + default project (idempotent)
```

`seed` reads `ADMIN_USERNAME` / `ADMIN_PASSWORD` from `.env`. Re-running it is safe; it
skips anything that already exists.

---

## 7. Run the server

**Development**
```bash
uvicorn app.main:app --host 127.0.0.1 --port 8000
```

Open <http://localhost:8000>. API docs (development only): <http://localhost:8000/api/docs>.

**Foreground production (single host)**
```bash
uvicorn app.main:app --host 127.0.0.1 --port 8000 --workers 2
```

See [Production hardening](#9-production-hardening) for TLS, a service unit, and a
reverse proxy.

---

## 8. Verify

```bash
# health
curl http://localhost:8000/api/health            # -> {"status":"ok"}

# public projects list
curl http://localhost:8000/api/projects           # -> [{"code":"ovVhjwB2Vdy",...}]

# admin guard (no session) -> 401
curl -i http://localhost:8000/api/auth/me
```

Then in a browser:
1. Visit `/` — the gallery loads the seeded project from the database.
2. Visit `/quote.html` — submit a quote; it is stored in `quote_submissions`.
3. Visit `/admin.html` — log in with the seeded credentials; the quote appears under
   "Quote submissions". Confirm the session cookie is `HttpOnly` / `Secure` /
   `SameSite=Strict` in DevTools → Application → Cookies.
4. Add/edit/delete a project; restart the server and confirm the data persists.

---

## 9. Production hardening

- `ENVIRONMENT=production` and `COOKIE_SECURE=true`.
- **Serve over HTTPS.** Either give uvicorn certs directly or (recommended) run behind a
  TLS-terminating reverse proxy.
- Run as an unprivileged OS user; restrict file permissions on `.env`.
- Firewall: expose only the proxy port; keep PostgreSQL on `localhost`.
- Rotate `ADMIN_PASSWORD` after first login (admin panel → Change password) and rotate
  `SECRET_KEY` / DB credentials periodically.

**systemd unit (Linux)** — `/etc/systemd/system/scanasaurus.service`:
```ini
[Unit]
Description=Scanasaurus backend
After=network.target postgresql.service

[Service]
WorkingDirectory=/opt/scanasaurus/backend
EnvironmentFile=/opt/scanasaurus/backend/.env
ExecStart=/opt/scanasaurus/backend/.venv/bin/uvicorn app.main:app --host 127.0.0.1 --port 8000 --workers 2
User=scanasaurus
Restart=on-failure

[Install]
WantedBy=multi-user.target
```
```bash
sudo systemctl daemon-reload && sudo systemctl enable --now scanasaurus
```

**nginx reverse proxy with TLS** (sketch):
```nginx
server {
    listen 443 ssl;
    server_name your.domain;
    ssl_certificate     /etc/letsencrypt/live/your.domain/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/your.domain/privkey.pem;
    location / {
        proxy_pass http://127.0.0.1:8000;
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-For $remote_addr;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

**Windows service:** run uvicorn under [NSSM](https://nssm.cc/) or Task Scheduler
("run whether user is logged on or not"), pointing at the venv's `uvicorn.exe`.

**Local HTTPS for testing** with [mkcert](https://github.com/FiloSottile/mkcert):
```bash
mkcert -install && mkcert localhost 127.0.0.1
uvicorn app.main:app --host 127.0.0.1 --port 8000 \
  --ssl-keyfile localhost+1-key.pem --ssl-certfile localhost+1.pem
```

---

## 10. Backups and maintenance

**Backup / restore**
```bash
pg_dump -U scanasaurus_app -h localhost scanasaurus > scanasaurus_$(date +%F).sql
psql   -U scanasaurus_app -h localhost scanasaurus < scanasaurus_2026-06-18.sql
```

**Dependency CVE scan**
```bash
pip install pip-audit
pip-audit
```

**Audit trail:** auth and admin actions are recorded in the `audit_log` table
(`login`, `login_failed`, `account_locked`, `logout`, `password_changed`, …). Old
sessions self-expire; you may periodically `DELETE FROM sessions WHERE expires_at < now();`.

---

## 11. Troubleshooting

| Symptom | Cause / fix |
|---|---|
| `SECRET_KEY must be a unique random value of at least 32 characters` | `.env` missing or `SECRET_KEY` too short / placeholder. Generate one (step 5). |
| `connection refused` / `could not connect` | PostgreSQL not running, wrong host/port, or `DATABASE_URL` typo. |
| `password authentication failed for user "scanasaurus_app"` | Role password in `DATABASE_URL` ≠ the password set in `provision.sql` / `CREATE ROLE`. |
| `relation "users" does not exist` | Migrations not applied — run `alembic upgrade head`. |
| `ADMIN_PASSWORD must be at least 12 characters` (seed) | Set a longer `ADMIN_PASSWORD` in `.env`. |
| Login succeeds but you're logged out immediately | Cookie not stored: serving over plain HTTP on a non-localhost host with `COOKIE_SECURE=true`. Use HTTPS, or set `COOKIE_SECURE=false` for that test only. |
| `403 Invalid or missing CSRF token` | A state-changing request lacked the `X-CSRF-Token` header. The frontend handles this automatically; for manual API calls send the token from `/api/auth/login` or `/api/auth/me`. |
| `429 Account temporarily locked` | Too many failed logins. Wait `LOCKOUT_MINUTES`, or clear `locked_until` on the user row. |
| `429 Too Many Requests` on quote submit | Rate limit hit (`QUOTE_RATE_LIMIT`). Expected anti-spam behavior. |
| API docs return 404 | `ENVIRONMENT=production` disables them by design. |

---

## 12. Schema changes / migrations

The schema is managed by Alembic (`backend/alembic/`). To change a model:

```bash
# 1) edit app/models.py
# 2) autogenerate a migration
alembic revision --autogenerate -m "describe the change"
# 3) review the generated file under alembic/versions/, then apply
alembic upgrade head
```

Roll back the last migration with `alembic downgrade -1`.
