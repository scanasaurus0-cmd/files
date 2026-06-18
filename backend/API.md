# Scanasaurus Backend — HTTP API Reference

Base origin (default): `http://localhost:8000`. The API and the static site share this
origin, so browser requests are same-origin (no CORS).

All request and response bodies are JSON unless noted.

---

## Authentication model

- **Login** sets an opaque session token in a cookie named `scanasaurus_session`
  (`HttpOnly`, `Secure`, `SameSite=Strict`). Only a SHA-256 of the token is stored
  server-side; the raw value never touches the database.
- Sessions expire on an **idle timeout** (`SESSION_IDLE_MINUTES`, default 30) and an
  **absolute lifetime** (`SESSION_ABSOLUTE_HOURS`, default 12). Logout revokes them.
- **CSRF:** every state-changing admin request (POST/PUT/PATCH/DELETE on admin
  endpoints) must include an `X-CSRF-Token` header whose value is the `csrf_token`
  returned by `/api/auth/login` or `/api/auth/me`. Public endpoints don't need it.
- Passwords are hashed with **Argon2id**.

### Auth tiers per endpoint

| Tier            | Requirement                                          |
|-----------------|------------------------------------------------------|
| Public          | none                                                 |
| Admin (read)    | valid session cookie                                 |
| Admin (write)   | valid session cookie **and** matching `X-CSRF-Token` |

---

## Errors & limits

- Errors use FastAPI's shape: `{"detail": "..."}` (string) or, for validation failures,
  `{"detail": [ {"loc": [...], "msg": "...", "type": "..."} ]}` with HTTP `422`.
- Common statuses: `401` not authenticated, `403` bad/missing CSRF, `404` not found,
  `409` duplicate, `422` validation, `429` rate-limited or account locked.
- **Rate limits** (configurable): login `LOGIN_RATE_LIMIT` (default 10/min), quote
  submission `QUOTE_RATE_LIMIT` (default 5/min), keyed by client IP.

---

## Endpoints

### Meta

| Method | Path           | Auth   | Description            |
|--------|----------------|--------|------------------------|
| GET    | `/api/health`  | Public | `{"status":"ok"}`      |

### Auth

#### `POST /api/auth/login` — Public (rate-limited)
Request:
```json
{ "username": "admin", "password": "••••••••" }
```
Response `200` (also sets the session cookie):
```json
{ "username": "admin", "role": "admin", "csrf_token": "…" }
```
Errors: `401` invalid credentials (generic, no user enumeration); `429` locked out or
rate-limited.

#### `POST /api/auth/logout` — Admin (session)
Revokes the current session and clears the cookie. Response `200`: `{ "ok": true }`.

#### `GET /api/auth/me` — Admin (session)
Returns the current admin and a fresh CSRF token (use after a page reload):
```json
{ "username": "admin", "role": "admin", "csrf_token": "…" }
```
Error: `401` if not logged in.

#### `POST /api/auth/change-password` — Admin (session + CSRF)
Request:
```json
{ "current_password": "old", "new_password": "at-least-12-chars" }
```
Response `200`: `{ "ok": true }`. Verifies the current password, enforces the minimum
length, and revokes all **other** sessions. Errors: `400` wrong current / too short /
unchanged; `403` missing CSRF.

### Projects

A project is the Matterport scan shown in the gallery: `{ code, title, description }`.

#### `GET /api/projects` — Public
Response `200`:
```json
[ { "code": "ovVhjwB2Vdy", "title": "Riverside Office Loft", "description": "…" } ]
```

#### `POST /api/projects` — Admin (session + CSRF)
Request (`code` must match `^[A-Za-z0-9_-]+$`, ≤64; `title` ≤200; `description` ≤2000):
```json
{ "code": "abc123", "title": "New scan", "description": "optional" }
```
Response `201` with the created project. Error: `409` if the code already exists.

#### `PUT /api/projects/{code}` — Admin (session + CSRF)
Replaces title/description (and may change the code). Response `200`. Errors: `404`
unknown code; `409` if renaming onto an existing code.

#### `DELETE /api/projects/{code}` — Admin (session + CSRF)
Response `204`. Error: `404` unknown code.

### Quote submissions

#### `POST /api/quotes` — Public (rate-limited)
Request (fields mirror the quote form; `email` is validated, booleans are real booleans):
```json
{
  "name": "Jane Doe",
  "email": "jane@example.com",
  "phone": "(555) 000-0000",
  "company": "Acme",
  "client_type": "Real estate agent",
  "square_footage": 2400,
  "address": "123 Main St",
  "dark_rooms": false,
  "exterior_scan": true,
  "vision_markers": true,
  "notes": "Two levels.",
  "needed_by": "2026-07-01",
  "urgency": "Standard — a few weeks"
}
```
Required: `name`, `email`, `client_type`. Others are optional (`square_footage` and
`needed_by` may be `null`). Response `201` with the stored submission (adds `id`,
`status: "new"`, `submitted_at`). The submitter's IP is stored only as a keyed hash.

#### `GET /api/quotes` — Admin (session)
Response `200`: list of submissions, newest first.

#### `PATCH /api/quotes/{id}` — Admin (session + CSRF)
Request: `{ "status": "new" | "contacted" | "closed" }`. Response `200` with the updated
submission. Error: `404` unknown id.

#### `DELETE /api/quotes/{id}` — Admin (session + CSRF)
Response `204`. Error: `404` unknown id.

---

## Example: an authenticated admin call (curl)

```bash
# 1) log in, saving cookies; capture the CSRF token from the JSON response
curl -c cookies.txt -X POST http://localhost:8000/api/auth/login \
  -H 'Content-Type: application/json' \
  -d '{"username":"admin","password":"••••••••"}'
# -> {"username":"admin","role":"admin","csrf_token":"THE_TOKEN"}

# 2) create a project using the cookie + CSRF header
curl -b cookies.txt -X POST http://localhost:8000/api/projects \
  -H 'Content-Type: application/json' \
  -H 'X-CSRF-Token: THE_TOKEN' \
  -d '{"code":"xZ9","title":"Demo","description":"hi"}'
```

> The browser frontend does all of this automatically: `api.js` sends cookies with
> `credentials: 'same-origin'` and attaches the `X-CSRF-Token` header on mutations.
