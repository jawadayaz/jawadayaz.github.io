---
name: jawadayaz.github.io
version: v01.01
sensitive: false
target: gh-pages
---

# SPEC — Centralized OAuth Callback Hub (`jawadayaz.github.io`)

## Current State
- **Version:** v01.01
- **Live URL:** https://jawadayaz.github.io/
- **Repository:** https://github.com/jawadayaz/jawadayaz.github.io (GitHub Pages user site, `main` branch root)
- **Purpose:** Eliminates GitHub Pages 404s when Google (or other OAuth providers) redirect to `https://jawadayaz.github.io/?code=...` using the centralized Google OAuth client. Works across Cloudflare Worker + GitHub Pages, Vercel/Railway, local CLIs, and central secret workers.

## Capabilities
- **100% Static, Zero Secrets, Zero External Requests:** Pure HTML/CSS/JS with `<meta name="referrer" content="no-referrer">`, zero cookies, zero tracking, zero API keys.
- **OAuth 2.0 & OAuth 1.0a Capture:** Extracts `code`, `oauth_verifier`, `state`, `scope`, and `error`/`error_description` from query or hash parameters.
- **One-Tap Copy:** Colour-blindness-safe dark-mode UI (`#0b1120` / `#131c31` / `#f5c842`, `>= 42px` touch targets, `390x844` mobile zero-overflow) with **Copy Full Redirect URL** and **Copy Code Only** buttons.
- **Strict Allowlisted App Return (Zero Open Redirects):** Optional auto-return ONLY for explicitly allowlisted `ALLOWED_APPS` slugs when `state` uses the convention `app:<slug>:<nonce>`, passing parameters in the URL fragment (`#oauth_code=...`) with a pause/cancel control.

## Change Log
- **2026-12-08 v01.00:** Initial release of centralized OAuth Callback Hub at https://jawadayaz.github.io/.
- **2026-12-08 v01.01:** Reduced allowlisted app auto-return delay from 2000ms to 600ms for snappy 1-click OAuth bounce-back.
