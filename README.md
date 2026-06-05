# Gavel — the bench, online

A concept UI for **Gavel**, a fictional professional social network for the judiciary. Built from a Claude Design handoff bundle as a single self-contained `index.html` — no build step, no dependencies to install.

> ⚠️ Everything here is **fictional**. All judges, courts, cases, sentences and statistics are invented for design-demonstration purposes only.

## What's inside

A warm, modern-fintech interface with five screens, all client-side:

- **Bench Feed** — a stream of "verdict" posts (case, sentence, fine, reactions)
- **Leaderboard** — podium + ranked list, sortable by years sentenced / fines levied / cases disposed
- **Badges** — earned and locked achievement medallions
- **Profile** — bench record, rank tier, badges, and a judge's verdicts
- **New verdict** — a compose form with a live "impact on your record" preview

The design ships with themeable tokens baked in (Arena direction, Terracotta accent, Bricolage Grotesque display type, Coin badges, Card-style scores).

## Tech

- React 18 + ReactDOM (via CDN UMD builds)
- Babel Standalone for in-browser JSX (CDN)
- Pure CSS with OKLCH color tokens; `[data-theme]` / `[data-direction]` / `[data-badge]` / `[data-score]` design switches
- Google Fonts: Bricolage Grotesque, Hanken Grotesque, Newsreader, Space Grotesk, Figtree, IBM Plex Mono

Everything (styles, data, icons, components, screens, app) is inlined into `index.html`.

## Run it

Open `index.html` directly in a browser, or serve the folder:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

An internet connection is required on first load to fetch React, Babel and the fonts from their CDNs.

## Deploy (GitHub Pages)

Push to GitHub, then in **Settings → Pages** select the default branch and `/ (root)`. The site is served straight from `index.html`.
