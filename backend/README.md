# Scanasaurus backend

A FastAPI + PostgreSQL backend that serves the Scanasaurus site and its API from a
single local origin. It stores **admin users**, **projects**, and **quote submissions**,
and replaces the old client-side login with real server-side authentication.

```
files/
  backend/        ← this app (FastAPI, SQLAlchemy, Alembic)
  frontend/       ← the static site, served by the backend at /
```

## Documentation

- **[SETUP.md](SETUP.md)** — full setup & operations runbook for whoever stands up the
  server (prerequisites → provisioning → config → run → production hardening →
  backups → troubleshooting). **Start here to deploy.**
- **[API.md](API.md)** — HTTP API reference (auth model, CSRF, every endpoint).
- This file — high-level overview and the security summary below.

The sections below are a condensed quick-start; SETUP.md is the authoritative guide.

## What's secured

| Area              | Measure                                                                   |
|-------------------|---------------------------------------------------------------------------|
| Passwords         | Argon2id hashing (`argon2-cffi`); auto-rehash on parameter changes        |
| Sessions          | Opaque 256-bit token; only its SHA-256 is stored; idle + absolute expiry  |
| Cookies           | `HttpOnly` + `Secure` + `SameSite=Strict`                                 |
| CSRF              | Per-session token required (header `X-CSRF-Token`) on every mutation       |
| Brute force       | Per-account lockout + slowapi rate limits on login and quote submission   |
| Injection         | SQLAlchemy ORM / bound parameters only                                     |
| Input             | Pydantic validation with type + length caps; RFC-compliant email check    |
| Headers           | CSP, HSTS, `X-Content-Type-Options`, `X-Frame-Options`, Referrer-Policy   |
| Enumeration       | Constant-time login (dummy hash) + identical error for bad user/password  |
| Secrets           | `.env` (gitignored); app refuses to boot with a weak/short `SECRET_KEY`   |
| Database          | Least-privilege role; bind to `localhost`; `scram-sha-256` auth           |
| Auditing          | Auth/admin events written to `audit_log`                                  |

---

## 1. Provision PostgreSQL (one time)

A local PostgreSQL 18 server is already installed and running as the
`postgresql-x64-18` service. Create a dedicated database and a **non-superuser**
application role. `psql` lives in the install's `bin` directory, e.g.
`C:\Program Files\PostgreSQL\18\bin\psql.exe`.

Run this as the `postgres` superuser (you'll be prompted for the postgres password
chosen during install). Replace `STRONG_DB_PASSWORD` with a long random value:

```sql
-- connect:  psql -U postgres -h localhost
CREATE ROLE scanasaurus_app LOGIN PASSWORD 'STRONG_DB_PASSWORD';
CREATE DATABASE scanasaurus OWNER scanasaurus_app;

-- least privilege: the app role owns its own schema and nothing more
\c scanasaurus
REVOKE ALL ON SCHEMA public FROM PUBLIC;
GRANT ALL ON SCHEMA public TO scanasaurus_app;
```

PowerShell one-liner equivalent (adjust the path/version if needed):

```powershell
$psql = "C:\Program Files\PostgreSQL\18\bin\psql.exe"
& $psql -U postgres -h localhost -v ON_ERROR_STOP=1 -c "CREATE ROLE scanasaurus_app LOGIN PASSWORD 'STRONG_DB_PASSWORD';"
& $psql -U postgres -h localhost -v ON_ERROR_STOP=1 -c "CREATE DATABASE scanasaurus OWNER scanasaurus_app;"
& $psql -U postgres -h localhost -v ON_ERROR_STOP=1 -d scanasaurus -c "REVOKE ALL ON SCHEMA public FROM PUBLIC; GRANT ALL ON SCHEMA public TO scanasaurus_app;"
```

**Network exposure:** confirm `postgresql.conf` has `listen_addresses = 'localhost'`
(the default) so the database is never reachable from the network, and that
`pg_hba.conf` uses `scram-sha-256` (not `trust`) for local connections.

## 2. Configure the app

```powershell
cd backend
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt

Copy-Item .env.example .env
# Generate a real secret:
python -c "import secrets; print(secrets.token_hex(32))"
```

Edit `.env`:
- `SECRET_KEY` → the generated value
- `DATABASE_URL` → `postgresql+psycopg://scanasaurus_app:STRONG_DB_PASSWORD@localhost:5432/scanasaurus`
- `ADMIN_USERNAME` / `ADMIN_PASSWORD` → your first admin login (password ≥ 12 chars)

## 3. Create tables and seed

```powershell
# from backend/, with the venv active and .env filled in
alembic upgrade head
python -m app.seed
```

## 4. Run

```powershell
uvicorn app.main:app --host 127.0.0.1 --port 8000
```

Open <http://localhost:8000>. The public gallery, quote form and admin panel all
work against the database now. Sign in at `/admin.html` with the seeded credentials.

API docs (development only): <http://localhost:8000/api/docs>.

---

## TLS for local HTTPS (recommended)

`Secure` cookies are accepted by browsers on `http://localhost`, so the default
setup works as-is. To exercise real HTTPS locally, issue a trusted cert with
[mkcert](https://github.com/FiloSottile/mkcert):

```powershell
mkcert -install
mkcert localhost 127.0.0.1
uvicorn app.main:app --host 127.0.0.1 --port 8000 `
  --ssl-keyfile localhost+1-key.pem --ssl-certfile localhost+1.pem
```

Then browse to <https://localhost:8000>. The generated `*.pem` files are gitignored.

## Production notes

- Set `ENVIRONMENT=production` (disables API docs, enables HSTS) and keep `COOKIE_SECURE=true`.
- Run behind a TLS-terminating reverse proxy, or supply real certs to uvicorn.
- Rotate `ADMIN_PASSWORD` after first login via the admin panel's "Change password".

## Maintenance

```powershell
pip install pip-audit
pip-audit            # check installed dependencies for known CVEs
```

## Possible future enhancements (not built)

- Email notification on new quote submissions (SMTP), with the DB as source of truth.
- TOTP-based two-factor authentication for admin accounts.
