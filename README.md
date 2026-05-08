# qbo-app-public-pages

Minimal public-facing pages required by Intuit's App Assessment for the **Internal Huru Integrations** developer app. These exist solely so Intuit has a hostable Privacy Policy / EULA / Disconnect URL to record on the app's metadata; the app itself is internal-use only and is **not** listed on the Intuit App Marketplace.

## Files

| File | Purpose | URL field on App Assessment |
|---|---|---|
| `index.html` | Brief overview / "host" page | Host URL |
| `privacy.html` | Privacy Policy | Privacy Policy URL |
| `eula.html` | End-User License Agreement / Terms | EULA URL |
| `disconnect.html` | Instructions to revoke OAuth | Disconnect URL |

## How to host

These pages must be **publicly reachable HTTPS URLs** so Intuit can fetch them during the App Assessment review. Two easy hosting options:

### Option A — GitHub Pages (recommended, free, ~5 min)

1. Create a new **public** GitHub repo, e.g. `huru-io/qbo-app-public`.
2. Copy these four `.html` files plus this README into the repo root.
3. Push to the default branch.
4. In repo Settings → Pages, set Source to "Deploy from a branch" → main → `/ (root)` → Save.
5. After ~30 seconds, the pages are live at e.g.:
   - `https://huru-io.github.io/qbo-app-public/`
   - `https://huru-io.github.io/qbo-app-public/privacy.html`
   - `https://huru-io.github.io/qbo-app-public/eula.html`
   - `https://huru-io.github.io/qbo-app-public/disconnect.html`

### Option B — huru.io subpath

Drop these files at e.g. `https://huru.io/legal/qbo/` if you control the Huru website. URLs would be `…/qbo/privacy.html`, etc. This looks more polished to Intuit's reviewer but takes more effort.

## After hosting

Take the four URLs (Host / Privacy / EULA / Disconnect) and paste them into the matching fields in the Intuit Developer Portal App Assessment questionnaire.

## What these are NOT

- Not a marketplace listing.
- Not user-facing — no actual users will read them; Intuit fetches them as part of self-attestation review.
- Not legally exhaustive — they are minimum-viable statements for a non-public, single-tenant internal app. If the app's scope ever changes (e.g., it touches third-party data or gets distributed), the policy must be revised.
