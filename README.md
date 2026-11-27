<div align="center">

![pgbulkhosteditor social preview](docs/assets/social-preview.png)

# PasarGuard Bulk Host Editor (`pgbulkhosteditor`)

**Safe, zero-credential browser UI for bulk editing, cloning, filtering, diff-previewing, and backing up [PasarGuard](https://github.com/PasarGuard/panel) hosts (`FA / EN / RU`).**

[![Open Web App](https://img.shields.io/badge/Live%20Web%20UI-GitHub%20Pages-2563eb?style=for-the-badge)](https://l8pygit.github.io/pgbulkhosteditor/)
[![License: MIT](https://img.shields.io/badge/License-MIT-059669?style=for-the-badge)](LICENSE)
[![Python 3.10+ Stdlib](https://img.shields.io/badge/Self%20Host-Python%20Stdlib-7c3aed?style=for-the-badge)](#personalized--self-hosted-setup-enable-direct-panel-login)

[Live Web App (Zero Credentials)](https://l8pygit.github.io/pgbulkhosteditor/) · [How It Works](#public-github-pages-workflow-recommended) · [Personalized Setup (Direct Panel Login)](#personalized--self-hosted-setup-enable-direct-panel-login) · [PasarGuard Host Docs](https://pasarguard.github.io/en/panel/host)

</div>

---

## Why `pgbulkhosteditor`?

- **Zero Credentials Required on Public GitHub Pages:** The public hosted page runs **100% locally in your browser via Swagger JSON**. Direct panel username/password and API token login are **disabled by default** on the public site so visitors never have to enter panel secrets on a third-party domain.
- **Tri-Lingual Interface (`FA / EN / RU`):** Full RTL Persian (`Vazirmatn`) and LTR English / Russian (`Inter`) UI, dark/light theme, and crisp icons.
- **Bulk Edit & Clone with Before/After Diff:** Rename remarks (`find/replace/prefix/suffix`), update/append/replace addresses (`{TUN1DOMAIN}`, `{SERVER_IP}`), switch ports (`null` for inbound default), clone whole host groups with auto-incremented priorities, and inspect exact field diffs before exporting.

---

## Public GitHub Pages Workflow (Recommended)

Open **[https://l8pygit.github.io/pgbulkhosteditor/](https://l8pygit.github.io/pgbulkhosteditor/)** directly in any browser:

1. Open your PasarGuard panel's Swagger UI (`/docs`) → run **`GET /api/hosts`** and copy or download the JSON array.
2. Paste or upload that JSON on **`pgbulkhosteditor`**.
3. Filter, select hosts, stage **Bulk Edits** or **Bulk Clones**, and inspect the **Diff Preview**.
4. Click **Export JSON (`PUT /api/hosts`)** and execute `PUT /api/hosts` in Swagger UI.

> Everything happens strictly inside your browser's memory — zero network calls to any third-party server.

---

## Personalized / Self-Hosted Setup (Enable Direct Panel Login)

Want to authenticate directly to your panel using Admin credentials or a `pg_key_...` API key? The direct API & proxy connector is included in this repository and automatically unlocked in two self-hosted ways:

### Option A — Local Python Proxy (`server.py`, Zero Dependencies)

Requires Python 3.10+ (no `pip install` needed). Running locally automatically unlocks the **Panel Login** tab alongside Cloudflare `1010` / CORS / `pg_key_` handling:

```bash
git clone https://github.com/l8PYGIT/pgbulkhosteditor.git
cd pgbulkhosteditor
python server.py
```

Then open `http://127.0.0.1:8787`.

### Option B — Personalized GitHub Actions Deployment

Deploy your own personal GitHub Pages copy with direct browser login enabled:

1. **Fork** this repository.
2. Go to **Settings → Secrets and variables → Actions → Variables** and create:
   - `ENABLE_PANEL_LOGIN` = `true` *(or trigger **Actions → Run workflow** with the checkbox enabled)*.
3. Under **Settings → Pages → Source**, choose **GitHub Actions**.

*(Note: Direct browser requests from your personal GitHub Pages site require your PasarGuard panel to use `https://` with permissive CORS headers.)*

---

## Development & Tests

```bash
python -m unittest test_app.py -v
```

- Community channels & feedback: [@l8PY4NET](https://t.me/l8PY4NET)
- License: [MIT](LICENSE)
