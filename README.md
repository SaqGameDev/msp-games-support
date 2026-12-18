# Support site — GitHub Pages-ready pack (NOT published yet)

Prepared 2026-12-19. This folder is a complete static site: copy its
contents to the root of a **separate public repository** and enable
GitHub Pages (Settings → Pages → Deploy from branch → `main` / root).
No build step, no JavaScript, no external assets. `.nojekyll` is included
so Pages serves the files as-is.

**Do not publish from the games repo** — that repo contains all 200 games'
source. This pack is deliberately separate and contains only these pages:

| File | Purpose |
|---|---|
| `index.html` | Studio page + index of all 200 games (name + bundle ID) |
| `support.html` | App Store **Support URL** target: contact email + FAQ |
| `privacy.html` | App Store **Privacy Policy URL** target |
| `404.html` | Not-found page |
| `.nojekyll` | Serve files verbatim on GitHub Pages |

Support email used throughout: **support@mrsaqlainproductions.com**
(no placeholders remain; privacy effective date is set to 19 December
2026 — update it in `privacy.html` if the site actually goes live on a
different date).

## Proposed URLs once hosted (assumptions stated)

The repo does not exist yet, so these are proposals, not live URLs.
GitHub account assumed: `SaqGameDev` (the account the games repo is on).

1. **Project site (recommended, simplest):** create a public repo named
   e.g. `msp-games-support`, Pages from `main`/root →
   - Support: `https://saqgamedev.github.io/msp-games-support/support.html`
   - Privacy: `https://saqgamedev.github.io/msp-games-support/privacy.html`
   - Index: `https://saqgamedev.github.io/msp-games-support/`
2. **User site:** repo named `SaqGameDev.github.io` →
   `https://saqgamedev.github.io/support.html` and
   `https://saqgamedev.github.io/privacy.html`
   (only one user site per account; don't use this if that name is wanted
   for something else).
3. **Custom domain** (if `mrsaqlainproductions.com` DNS is under your
   control — the support email uses that domain, but DNS control has not
   been verified here): point e.g. `www.mrsaqlainproductions.com` at
   Pages, add a `CNAME` file containing `www.mrsaqlainproductions.com`,
   enable Enforce HTTPS →
   - Support: `https://www.mrsaqlainproductions.com/support.html`
   - Privacy: `https://www.mrsaqlainproductions.com/privacy.html`

Whichever option is chosen, the exact final URLs go into every game's
App Store Connect record (`support_url` / `privacy_policy_url` in
`../app-store-metadata.json` / `.csv`, currently `TODO_USER_SUPPLY`) and
must be publicly reachable — Apple checks that the support URL loads and
contains contact information, and the privacy URL must load for every app.

## Privacy claims — verified against the games, 2026-12-19

The policy's claims were checked against the actual code/presets, not
assumed: 0 network API calls in any game's scripts (no HTTP/WebSocket/
socket usage), Android `permissions/internet=false` in all 400 Android
presets, all 16 iOS privacy usage descriptions empty in all 200 iOS
presets, no ads/analytics/IAP code, high scores/settings only in a local
`user://` ConfigFile. "Data Not Collected" is truthful for all 200.
