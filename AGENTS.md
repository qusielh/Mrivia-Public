# Project Rules

## Purpose

This repository contains the Mrivia website and game logic: sign-in, intro, classic and bloom lobbies, all game modes, and the backend that supports them. It must not contain personal data, secrets, admin tools, payment or blockchain content, or private links.

## Stack

- Language: JavaScript and HTML with static JSON data
- Runtime: Node.js 18 or newer
- Framework: Express 5 and Socket.IO 4
- Package manager: npm
- Database: libSQL-compatible database configured by environment variables
- Key libraries: @libsql/client, cookie-parser, cors

## Commands

| Task | Command |
|---|---|
| Install | `npm install` |
| Start | `npm start` |
| Test | `npm test` |

## Conventions

- Keep game rules in `gameCore.js` or the matching file under `modes/`.
- Keep deployment values in environment variables listed in `env.example`.
- Do not commit `.env`, tokens, database URLs, cookie secrets, logs, build outputs, or temporary files. Local scratch goes in the gitignored `tmp/` folder.

## Boundaries

- No personal pages, social links, biographies, payment or blockchain flows, admin pages, or invented community names.
- No secrets or personal information in code, docs, commit messages, or git metadata.
- Never force-push `main` without explicit owner authorization.
- Keep the landing-page intro in `index.html` separate from the README inline animation: the landing intro plays once and fades to sign-in; the README showcase loops.

## Documentation map

- `docs/INDEX.md` - start here; map of all project docs and current focus.
- `docs/STATE.md` - current verified truth, constraints, and next actions.
- `docs/WORKLOG.md` - newest-first history with verification evidence.
- `docs/DECISIONS.md` - ADRs for intro, rail-card, open-access, and landing-intro choices.
- `docs/DEVNOTES.md` - experiments, bloat inventory, cleanup log.
- `docs/ARCHITECTURE.md` - components, flows, invariants, security boundaries.
- `docs/RELEASES.md` - tagged releases and unreleased commit ranges.
- `docs/PERFORMANCE.md` - measured intro playback and rail-tile geometry.
- `docs/GUIDE.md` - user-facing deep guide linked from the README.

## Current focus

No change is in progress. The 2026-12-24 README intro (`9a71b22`), rail-card (`80b1ace`), website-access audit, and project-memory work are complete. The only open follow-up is verifying a live public deployment when a deployment URL and hosting configuration are available; none is recorded in this repository.

## Verification

- `npm test` runs `node scripts/check-syntax.js`; it must report `Syntax check passed for 13 JavaScript files.` (update the count when adding or removing JavaScript files).
- `git diff --check` must report no whitespace errors.
- README changes must keep 38 `<img>` elements, 5 anchor-wrapped rail images, a link to `docs/GUIDE.md`, no Markdown tables, and no missing local image paths; bump `?v=` cache keys when replacing referenced files (`?v=8` for the inline intro, `?v=2` for the five rail tiles).
- Asset changes: record new measurements in `docs/PERFORMANCE.md` and update `docs/STATE.md` and `docs/WORKLOG.md` in the same change. The intro must stay 1920x1080 opaque full-canvas WebP with constant 17 ms frames unless a new ADR supersedes ADR-0001; rail tiles use the shared 343x126 RGBA mask unless superseded.
