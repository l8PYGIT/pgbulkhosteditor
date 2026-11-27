<div align="center">

![pgbulkhosteditor social preview](docs/assets/social-preview.png)

# PasarGuard Bulk Host Editor (`pgbulkhosteditor`)

**Batch-edit, clone, filter, diff-preview, and back up [PasarGuard](https://github.com/PasarGuard/panel) host entries from a zero-dependency browser UI.**

[![Open Web App](https://img.shields.io/badge/Live%20Web%20UI-GitHub%20Pages-2563eb?style=for-the-badge)](https://l8pygit.github.io/pgbulkhosteditor/)
[![License: MIT](https://img.shields.io/badge/License-MIT-059669?style=for-the-badge)](LICENSE)
[![Python 3.10+ Stdlib](https://img.shields.io/badge/Local%20Proxy-Python%20Stdlib-7c3aed?style=for-the-badge)](#2-local-proxy-mode-recommended-for-cloudflare--strict-cors)

[Live Web App](https://l8pygit.github.io/pgbulkhosteditor/) · [Features](#features) · [Quick Start](#usage-modes) · [PasarGuard Host Docs](https://pasarguard.github.io/fa/panel/host) · [Troubleshooting](#troubleshooting)

</div>

---

## Why `pgbulkhosteditor`?

Managing dozens of PasarGuard hosts one by one inside the panel dashboard quickly becomes repetitive and error-prone — especially when updating tunnel domains (`{TUN1DOMAIN}` → `{TUN2DOMAIN}`), renaming server remarks across inbounds, or duplicating an entire server group for a new relay node.

**`pgbulkhosteditor`** loads your hosts via `GET /api/hosts`, lets you filter, stage bulk edits or clones in the browser with clear **Before / After diffs**, download instant JSON backups, and commit everything cleanly in a single `PUT /api/hosts` request.

> **Security & Privacy First:** No third-party backend, no telemetry, and no analytics. Credentials stay strictly in your browser memory (Direct mode) or travel directly from your own machine (Local Proxy mode).

---

## Features

| Capability | Description |
| --- | --- |
| **Bulk Edit** | Find/replace/prefix/suffix on `remark`; set, replace text, append, or remove entries in `address`; switch `port` or reset to `null` (inbound default ⚙️); rewrite `inbound_tag`, `sni`, `host`, `path`, `is_disabled`, and `allowinsecure`. |
| **Bulk Clone** | Duplicate selected hosts in one click (`id` stripped, `priority` auto-incremented) with custom remark suffixes and new tunnel/relay addresses. |
| **Stage First, Diff Before Save** | Modified rows highlight in amber and newly cloned rows in green. Inspect every changed field in the **Diff Preview** modal before touching your live panel. |
| **Interactive Field Guides & Built-in Docs** | Section-level `?` toggletips plus an in-app **Documentation Viewer** covering PasarGuard override precedence, format variables (`{SERVER_IP}`, `{USERNAME}`, `{JALALI_EXPIRE_DATE}`, etc.), and API error fixes. |
| **1-Click Backups & Bulk Delete** | Export full pre-edit JSON snapshots (`pasarguard-hosts-backup-*.json`) and run confirmed bulk deletions (`POST /api/hosts/bulk/delete`). |
| **3 Connection Transports** | Direct browser `fetch()` on GitHub Pages, local Python proxy (`server.py`) for Cloudflare / CORS-locked panels, and Offline Swagger JSON import/export. |

---

## Usage Modes

### 1. Public Web App (GitHub Pages — Zero Install)

Open **[https://l8pygit.github.io/pgbulkhosteditor/](https://l8pygit.github.io/pgbulkhosteditor/)** in any modern browser:

1. Enter your PasarGuard Panel Base URL (e.g. `https://panel.example.com` — trailing `/dashboard` paths are normalized automatically).
2. Sign in with **Admin Username + Password** (`POST /api/admin/token`) or paste a **Bearer JWT / `pg_key_...` API Key**.
3. Click **اتصال و دریافت هاست‌ها** (Connect & Load Hosts).

> **Browser Requirement:** Because GitHub Pages is served over `https://`, your PasarGuard panel must also use `https://` and allow browser CORS requests in **Direct Mode**. If your panel blocks CORS or sits behind strict Cloudflare rules, use Mode 2 or Mode 3 below.

### 2. Local Proxy Mode (Recommended for Cloudflare & Strict CORS)

Uses only Python 3.10+ standard library modules (`pip install` not required):

```bash
git clone https://github.com/l8PYGIT/pgbulkhosteditor.git
cd pgbulkhosteditor
python server.py
```

Open **`http://127.0.0.1:8787`**. The UI probes `/health` automatically and switches to the local `/proxy` transport, which:
- Forwards browser `User-Agent` & `Accept` headers (avoids Cloudflare `error code: 1010`),
- Preserves HTTP methods across `301`/`302` redirects (avoids `405 Method Not Allowed`),
- Maps `pg_key_...` API keys to `X-Api-Key` automatically,
- Supports optional self-signed certificate bypass (`insecureSsl`).

### 3. Offline Swagger JSON Mode (Zero Network Access Required)

If you prefer never giving the UI direct credentials:

1. Open your panel's Swagger UI (`/docs`) and run `GET /api/hosts`.
2. Click **JSON آفلاین** in `pgbulkhosteditor` and paste or upload the JSON array.
3. Perform all bulk edits, clones, and diff checks locally.
4. Click **خروجی JSON تغییرات**, copy the generated payload, and execute `PUT /api/hosts` in Swagger UI.

---

## Troubleshooting

| Symptom | Root Cause | Solution |
| --- | --- | --- |
| Browser network/CORS error on GitHub Pages | Panel `ALLOWED_ORIGINS` blocks cross-origin browser requests or panel uses plain `http://`. | Run `python server.py` locally or use **JSON آفلاین** with Swagger `/docs`. |
| `error code: 1010` (Cloudflare) | Cloudflare Browser Integrity Check blocked default CLI requests. | Use **Direct Browser Mode** or **`server.py`** (which forwards standard browser headers). |
| `405 Method Not Allowed` | URL included `/dashboard`, or a `301/302` redirect downgraded `POST` to `GET`. | Both `index.html` and `server.py` strip `/dashboard` and preserve `POST` redirects automatically. |
| `401 Could not validate credentials` | PasarGuard `pg_key_...` API keys use `X-Api-Key`, not `Authorization: Bearer`. | Upgrade to the latest version (handled automatically for keys starting with `pg_key_`). |

---

## Development & Verification

```bash
python -m unittest test_app.py -v
```

- Single-file frontend (`index.html`), zero-dependency Python proxy (`server.py`), and CI + Pages deployment workflow (`.github/workflows/pages.yml`).
- Community channels & feedback: [@l8PY4NET](https://t.me/l8PY4NET)

## License

Released under the [MIT License](LICENSE).
