# Reputation Hub — Landing Page

Marketing landing page for [@reputationListBot](https://t.me/reputationListBot), a Telegram bot that lets group members upvote and downvote each other by replying with `+` or `−`.

**Live site:** [reputationhub.dedyn.io](https://reputationhub.dedyn.io)

## About

Single-page static site built with plain HTML, CSS, and JavaScript — no build step, no dependencies. Hosted on GitHub Pages with a custom domain.

**Sections:**
- Hero with animated Telegram chat mock and floating leaderboard card
- Features grid (daily vote budget, leaderboards, streaks & milestones, silent mode, donate reputation, per-group stats, EN & IT support)
- How it works — three steps
- Community links

**Design details:**
- Geist + Geist Mono fonts
- Light / dark theme toggle (persisted in `localStorage`, respects `prefers-color-scheme`)
- Fully responsive down to mobile
- Respects `prefers-reduced-motion`

## Structure

```
index.html   # entire page — styles, markup, and scripts
logo.png     # brand logo
CNAME        # custom domain for GitHub Pages
```

## Deployment

Pushed to `main` → served by GitHub Pages at `reputationhub.dedyn.io`. No CI needed.

## Links

| | |
|---|---|
| Bot | [@reputationListBot](https://t.me/reputationListBot) |
| Channel | [@infoReputationHub](https://t.me/infoReputationHub) |
| Community | [@reputationhubgroup](https://t.me/reputationhubgroup) |
