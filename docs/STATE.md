# State

- **Profile:** product
- **Last verified:** 2026-12-25 @ `80b1ace` (latest code change; docs and publication record updated 2026-12-25)
- **Overall status:** working

Current truth only. History belongs in [WORKLOG.md](WORKLOG.md); rationale belongs in [DECISIONS.md](DECISIONS.md). Docs map: [INDEX.md](INDEX.md).

## Works

- **Syntax check:** `npm test` runs `node scripts/check-syntax.js` and passed for 13 JavaScript files on 2026-12-24. `git diff --check` is clean.
- **README inline intro:** `assets/screenshots/intro/mrivia-intro.webp` is a 1920x1080, 676-frame, opaque full-canvas VP8 WebP (`quality 75`, 6,837,572 bytes, SHA-256 `DCB2CBD3E5F0BDBFCE58D0D4A55C05315679474D36DD5BCBC7F5E6A9EBA4C108`). Every frame has a constant 17 ms duration, total loop time is 11,492 ms, loop count is 0, there is no `ALPH` chunk, and all ANMF flags are 0. `ffmpeg` decoded the full file without errors on 2026-12-24. Full-frame RGB PSNR against the 676 source frames is 43.93 dB mean, 43.15 dB p05, and 43.06 dB minimum; luma PSNR is 44.49 dB mean, 44.03 dB p05, and 43.97 dB minimum. Chrome played a full 12.5 s loop in headless mode at 33.6 fps and a 3 s visible-window sample at 38.0 fps on a 60 Hz machine; browser image-animation scheduling, not decode time, sets that cadence. Details are in [PERFORMANCE.md](PERFORMANCE.md).
- **README mode-rail cards:** All five files `assets/screenshots/modes/rail-classic.webp`, `rail-pixelary.webp`, `rail-recipe.webp`, `rail-minele.webp`, and `rail-szc.webp` are 343x126 RGBA lossless WebP tiles. Each shares the same fitted rounded-rectangle mask (`X0=7.5`, `Y0=1.55`, `X1=349.5`, `Y1=126.55`, `R=36.0`, crop `(7,1,350,127)`, 8x supersampling), with alpha 0 at all four corners, 137 at edge midpoints, and 93.29% of pixels fully opaque. Original pixels inside the border and its anti-aliased edge were kept, and prototypes were composited on white and dark backgrounds and inspected at zoom on 2026-12-24.
- **README integrity:** `README.md` has 38 `<img>` elements, 5 anchor-wrapped rail images, a link to `docs/GUIDE.md`, no Markdown tables, no emoji, and no missing local image or link references as of 2026-12-24. Cache-busting keys are `?v=8` for the inline intro and `?v=2` for the five rail tiles.
- **Repository publication:** On 2026-12-25, commits `9a71b22`, `80b1ace`, and `9a03e5e` were pushed to `origin/main` over HTTPS HTTP/1.1 and the remote ref matched local `HEAD` at `9a03e5e2b0a065c4b0bf1171252c61f0116f3442` before this docs-only follow-up commit. Earlier pushes had failed with HTTP 408 while upload speed was roughly 25-37 KB/s; the successful push completed once upload recovered to about 203 KB/s. No deploy key or SSH key was created.
- **Website access model:** Repository code has no invitation, allowlist, or permission gate. The landing page `/` is public; `/api/auth/check-or-register` creates an account for any valid, non-profane, unused 3-16 character username, with an optional custom password or a generated `MINE_` key, and sets a signed session cookie. Protected pages and APIs use `requireAuth`, which checks only for a valid signed `mt_user_id` cookie for an existing, non-suspended account. Only suspended accounts and banned device cookies/IDs are refused. See [ARCHITECTURE.md](ARCHITECTURE.md) and ADR-0003 in [DECISIONS.md](DECISIONS.md).
- **Public repository metadata:** GitHub API reported `private=false`, `has_pages=false`, `homepage=""`, and `default_branch="main"` on 2026-12-24. The repository is public source; no live deployment URL is recorded in it.
- **Server defaults:** `server.js` binds to `HOST` (default `127.0.0.1`) on `PORT` (default `5000`), creates the `users`, `banned_devices`, and `username_changes` tables on boot, then wires routes, static files, and Socket.IO. `config.js` and `server.js` require `COOKIE_SECRET`, `DATABASE_URL`, and `DATABASE_AUTH_TOKEN`.

## Broken / known issues

- **Hosted deployment reachability is unverified:** No live URL, reverse-proxy rule, or hosting configuration is recorded in this repository. A public deployment should serve the open registration flow described above if it runs this code without an external gate, but that cannot be confirmed from source alone. This is an evidence gap, not a failing test.
- **Browser animation cadence is below 60 fps:** The README intro is an animated `<img>`, and Chrome's image-animation scheduler paced it at roughly 34-38 fps on a 60 Hz display even though each frame is held for 17 ms and decodes in about 24 ms median. This is a browser scheduling limit documented in `GUIDE.md`; it does not affect the canvas-based landing-page intro.
- **Automated test coverage is syntax-only:** `npm test` checks JavaScript syntax but there is no automated unit, integration, or browser test suite in the repository. Gameplay and auth behavior were verified by source review, not by an end-to-end test run in this session.

## In progress

None. The 2026-12-24 intro, rail-card, access-audit, and project-memory work is complete.

## Next actions

1. When a public deployment URL and hosting configuration exist, open it from an outside network, confirm the landing page and username registration work without an invitation, and record the result in `WORKLOG.md`. Do not commit secrets or private hosting details.
2. If runtime regressions need protection, add an automated integration test for registration, session cookies, room creation, and a minimal two-player room flow; update the `npm test` description and `AGENTS.md` verification section when that suite exists.

## Risks and constraints

- `DATABASE_URL`, `DATABASE_AUTH_TOKEN`, and `COOKIE_SECRET` must be set before boot; missing values throw and the server does not start.
- Rooms, `userCache`, `bannedDeviceIdsSet` (loaded into `routes.js`), solo anti-replay state, and timers live in one Node process's memory. A restart drops active rooms and only completed matches already persisted to the database keep their points.
- Public rooms are reachable by anyone who reaches the server; there is no invite gate. Abuse control relies on account suspension and device-ban records. Device-ban enforcement uses a signed cookie/client token and is not a strong identity check.
- Default `HOST=127.0.0.1` makes a fresh local run reachable only on that machine; serving the public requires an explicit `HOST`/network setup outside the repository.
- README intro playback depends on the browser's animated-image scheduler; cache-busting query keys in `README.md` must be bumped whenever the referenced file changes.

## Known inconsistencies

None found in the 2026-12-24 review. `README.md`, `docs/GUIDE.md`, `package.json` (`1.0.0`), and the server code agree on mode counts, room caps, timers, account behavior, required environment variables, and asset cache keys.

## Resume here

- **Read first:** [INDEX.md](INDEX.md), then this file, then the latest entry in [WORKLOG.md](WORKLOG.md).
- **Next command:** `npm test`
- **Blocked by:** Nothing for repository work. Hosted-deployment verification is blocked by the absence of a live URL and hosting configuration in this repository.
