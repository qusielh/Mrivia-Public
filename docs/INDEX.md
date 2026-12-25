# Mrivia - Documentation Index

- **Profile:** product
- **Status:** working
- **Last verified:** 2026-12-24 @ `80b1ace` (latest code change; project memory added in the following docs commit and publication recorded 2026-12-25)
- **Repository:** GitHub `origin` (public repository; refer to local `git remote -v` for the URL, which is intentionally not repeated in tracked docs)
- **Audience:** Maintainers and contributors working on the Mrivia game server, browser pages, and README showcase

## What this is

Mrivia is a Minecraft-themed multiplayer party game: players pick a username on the landing page, enter one of two lobbies, join a public or private room, and play Classic Mrivia, Pixelary, Recipe Guess, Minele, or SZC Duel. The repository contains the Express and Socket.IO server, the in-memory room and round engine, all five mode handlers, the hand-written HTML pages, static Minecraft word and recipe data, and the README screenshot showcase.

## Reading order

1. [STATE.md](STATE.md) - what is true right now, verified issues, and next actions.
2. [WORKLOG.md](WORKLOG.md) - what changed recently and how it was verified.
3. [DECISIONS.md](DECISIONS.md) - why the current intro, rail-card, and open-access designs exist.
4. [DEVNOTES.md](DEVNOTES.md) - active experiments, bloat inventory, and cleanup log.
5. [ARCHITECTURE.md](ARCHITECTURE.md) - components, data flow, invariants, and security boundaries.
6. [RELEASES.md](RELEASES.md) - tags, release contents, and unreleased commits.
7. [GUIDE.md](GUIDE.md) - the user-facing deep guide linked from the README.
8. [PERFORMANCE.md](PERFORMANCE.md) - measured intro decode/playback results and rail-tile geometry.

`LEGACY.md` and `SECURITY.md` are not present. This project is not a rebuild, so there is no legacy analysis to record; the security model and trust boundaries are summarized in `ARCHITECTURE.md`, and `STATE.md` lists the open verification gap around hosted deployment.

## Document map

| Document | Purpose | Status |
|---|---|---|
| [STATE.md](STATE.md) | Current truth and next actions | current |
| [WORKLOG.md](WORKLOG.md) | Chronological change history | current |
| [DECISIONS.md](DECISIONS.md) | Durable architecture and asset decisions | current |
| [DEVNOTES.md](DEVNOTES.md) | Cleanup map and inventory | current |
| [ARCHITECTURE.md](ARCHITECTURE.md) | Structure, data flow, and invariants | current |
| [RELEASES.md](RELEASES.md) | Release record and unreleased range | current |
| [GUIDE.md](GUIDE.md) | User-facing deep guide | current |
| [PERFORMANCE.md](PERFORMANCE.md) | Intro playback and rail-tile measurements | current |
| [../README.md](../README.md) | User-facing showcase | current |
| [../AGENTS.md](../AGENTS.md) | Project-local contributor rules | current |

## Quick commands

| Task | Command |
|---|---|
| Install | `npm install` |
| Test | `npm test` (runs `node scripts/check-syntax.js` over 13 JavaScript files) |
| Build | None; pages are static HTML/CSS/JS served directly |
| Run | `npm start` after setting `DATABASE_URL`, `DATABASE_AUTH_TOKEN`, and `COOKIE_SECRET` |
| Scope check | `git diff --check` |

## Current focus

No code change is in progress. On 2026-12-24 the README inline intro was replaced with a smooth-looping opaque 1920x1080 WebP (`9a71b22`), the five mode-rail cards were trimmed to rounded RGBA tiles (`80b1ace`), and the repository was confirmed to have no invitation gate in its server code. Those commits and the project-memory commit (`9a03e5e`) were pushed to `origin/main` on 2026-12-25 and the remote ref was verified. The open follow-up is verifying a live public deployment when a deployment URL and hosting configuration are available; none is recorded in this repository.

## Related

- Project rules: [../AGENTS.md](../AGENTS.md)
- Repository: public GitHub remote `origin` (URL in local git configuration)
