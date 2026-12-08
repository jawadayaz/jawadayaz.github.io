# CLAUDE.md — jawadayaz.github.io

## Current State
- **Version:** v01.01
- **Live URL:** https://jawadayaz.github.io/
- **Repo:** `jawadayaz/jawadayaz.github.io` (GitHub Pages user site deployed from `main`)
- **Purpose:** Centralized static OAuth callback hub for all apps sharing the `https://jawadayaz.github.io` OAuth redirect URI across Cloudflare, GitHub Pages, Vercel, Railway, and local CLIs.

## Security Rules
- Public repository: NEVER commit secrets, tokens, private URLs, or personal PII.
- `ALLOWED_APPS` in `index.html` must remain a strict hardcoded allowlist — NEVER redirect to arbitrary URLs supplied in query/hash parameters.

## Change Log
- **2026-12-08 v01.00:** Created and deployed centralized static OAuth Callback Hub to https://jawadayaz.github.io/.
- **2026-12-08 v01.01:** Reduced allowlisted app auto-return delay to 600ms.
