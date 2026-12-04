# finance-brief-site

Public information site for **Personal Finance Brief**, a private, single-user, read-only personal finance tool. It exists for Plaid registration: the app website, privacy policy, security summary, app icon and an OAuth redirect page.

This repository holds **static pages only**. It contains no application code, configuration, secrets or financial data, and it never should.

| Page | URL path |
|---|---|
| Home | `/` |
| Privacy policy | `/privacy.html` |
| Security | `/security.html` |
| OAuth redirect URI | `/oauth/` (forwards to `http://localhost:8000/oauth` with Plaid's query string) |
| App icon (1024 × 1024) | `/logo.png` |

Served with GitHub Pages from the `main` branch root.
