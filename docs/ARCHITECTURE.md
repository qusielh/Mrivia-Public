# Architecture

- **Profile:** product
- **Status:** working
- **Last verified:** 2026-12-24 @ `80b1ace` (code; docs initialized in the following docs commit)
- **Audience:** Maintainers and contributors
- **Audience note:** This document explains how the code is organized; user-facing rules live in [GUIDE.md](GUIDE.md) and the showcase in [../README.md](../README.md). Docs map: [INDEX.md](INDEX.md).

## Overview

Mrivia is a single Node.js process that serves static HTML pages and a JSON API through Express 5 and handles live multiplayer gameplay through Socket.IO 4. The server owns all authoritative game state in memory: rooms, player seats, round clocks, hidden words, guesses, strokes, and scores. Persistent account and score data lives in a libSQL-compatible database. Completed match scores are written to the database before the room is removed from memory. There is no client build step and no frontend framework; each screen is a hand-written HTML file with inline CSS/JavaScript, Bootstrap is loaded from a CDN on the pages, and Socket.IO is served by the Node process.

## Components

| Component | Responsibility | Location |
|---|---|---|
| Server bootstrap | Reads required environment variables, creates Express/HTTP/Socket.IO servers, creates the libSQL client and in-memory `db` adapter, creates tables (`users`, `banned_devices`, `username_changes`), wires the core engine, routes, static files, and sockets, then listens on `HOST` (default `127.0.0.1`) and `PORT` (default `5000`). | `server.js` |
| Configuration and shared state | Requires `COOKIE_SECRET`, defines mode player caps (6, 6, 4, 4, 2) and round counts (12, 6, 8, 4, 5), holds `userCache`, `activeRooms`, `deletionTimeouts`, loads the four JSON item banks into memory, and builds masked word payloads. | `config.js` |
| HTTP routes and accounts | Serves page routes with `requireAuth` guards, 301-redirects legacy `.html` URLs to clean paths, handles registration/login/logout/password/username changes, matchmaking and private-room creation/joining, profile/rank/leaderboard queries, and solo score updates. Uses signed cookies, HMAC password hashing, suspension checks, and device-ban records. | `routes.js` |
| Socket handler | Parses socket handshake cookies, verifies the session user, joins rooms, emits room configuration and game state, and handles `leave_queue`, `player_ready`, `player_leave_match`, `submit_guess`, `draw_stroke`, `clear_canvas`, `undo_stroke`/`undo_canvas`, `szc_submit_choice`, and `disconnect`. | `socketHandler.js` |
| Core game engine | Drives room phases from waiting through public-queue timing, game waiting, countdown, per-round clocks, intermission, and match end; emits room events; persists match scores and deletes rooms; exposes helpers mode handlers call. | `gameCore.js` |
| Mode 0 - Classic Mrivia | Picks trivia answers, hides letters, reveals one letter periodically, builds the word-length-based round clock, validates exact guesses, and awards decreasing points to correct solvers. | `modes/mode0.js` |
| Mode 1 - Pixelary | Assigns painter turns, broadcasts masked/secret state, handles drawing strokes/clear/undo, awards guesser and painter points, handles painter inactivity/early turn completion and round cap for remaining eligible players. | `modes/mode1.js` |
| Mode 2 - Recipe Guess | Picks a recipe item, reveals ingredients over the round, checks the resulting item name, and awards 200/150/100/50 points for first through fourth correct solvers. | `modes/mode2.js` |
| Mode 3 - Minele | Picks 3-7 letter words, runs the shared synchronized row clock and row results, evaluates letter feedback, and awards 200/150/100/50 points for first through fourth solvers. | `modes/mode3.js` |
| Mode 4 - SZC Duel | Runs the two-player mob-choice duel (skeleton, creeper, zombie), 30-second choice clock, best-of-five round flow, tie replay, and 250-point payout; zeroes scores on leave/disconnect and starts immediately when both players are present. | `modes/mode4.js` |
| Pages | Landing/sign-in (`index.html`), classic lobby (`lobby.html`), bloom lobby (`lobby_bloom.html`), public/private queue (`queue.html`), game boards (`Mrivia.html`, `Pixelary.html`, `Recipe.html`, `Minele.html`, `SZC.html`), and solo pages (`minele_solo.html`, `szc_solo.html`). | repository root `*.html` |
| Moderation | Normalizes text (including leetspeak) and checks a profanity list before usernames, chat/guesses, and guesses/chat paths; `profanity_list.txt` lists filtered terms. | `profanityFilter.js`, `profanity_list.txt` |
| Data banks | Static JSON word/item lists loaded into memory for Classic, Pixelary, Recipe, and Minele; Minele also reads its dictionary directly. | `mrivia_data.json`, `pixelary_data.json`, `recipe_data.json`, `minele_data.json` |
| Assets and PWA manifest | Logo, title/sign-in images, README screenshots, trimmed rail cards, the README intro WebP, icons, manifest, and background image. | `assets/`, `manifest.json` |
| Syntax test | Runs `node --check` over project JavaScript files, skipping `node_modules`, `.git`, `assets`, and `recipe_data`. | `scripts/check-syntax.js` |

## Data flow

1. **Page load:** Express serves `/` from `index.html` unless the request has a valid session and is not device-banned, in which case it redirects to `/lobby`. `/api/auth/check-or-register` creates an account for a valid username or returns `{ exists: true }`; `/api/auth/login` verifies a custom password (HMAC) or `MINE_` key and sets the signed `mt_user_id` cookie. All lobby, queue, game, solo, and profile routes pass through `requireAuth`, which accepts only a signed `mt_user_id` cookie whose user exists and is not suspended.
2. **Room entry:** A public `POST /api/matchmaking/join` places the player into the first non-custom waiting room of that mode with a free seat, or creates a random-hex waiting room, and sets the signed `mt_room_id` cookie. SZC (mode 4) redirects directly to `/szc`; other modes go to `/queue`. A private `POST /api/rooms/create` makes a `SAKURA-####` custom waiting room; `POST /api/rooms/join` checks the code, waiting status, and capacity before setting `mt_room_id`.
3. **Socket join:** Pages open a Socket.IO connection and emit `join_match`. The handler verifies signed cookies, loads the cached or database username, refuses suspended/missing users or expired/full/already-started mismatches, joins the Socket.IO room, clears any pending deletion timeout, marks the player reconnected, and emits `room_config`. For SZC with two waiting players it locks the room, emits `szc_match_start`, and starts the universal loop immediately.
4. **Match start:** A public room's 120-second queue timer runs while waiting. At expiry, fewer than three players are sent `redirect_to_lobby` and the room is deleted; otherwise the room enters `game_waiting` with a 10-second clock, emits `redirect_to_game`, and runs `runGameWaitingPhase`. A custom room transitions when all seated players press ready and at least two are present, with a 5-second waiting clock. After the waiting clock, `game_countdown` runs a 5-second countdown, then the status becomes `started` and `initiateUniversalGameLoop` snapshots `initialPlayers`, copies the item pools into `room.itemPools`, initializes `room.gameScores`, and starts round 1.
5. **Round loop:** `executeNextEngineRound` calls the mode's optional `beforeNextRound`, increments `currentRound`, ends the match if it exceeds `maxRounds`, asks the mode to pick a target, and then either emits SZC's `szc_round_start`/turn ticker or emits `round_init` and `leaderboard_update` for the other modes and starts the per-second round clock. Clients send guesses/strokes/choices; the mode handler evaluates them on the server, updates scores, and emits chat/leaderboard/row/state events. When the round clock ends, mode-specific inactivity handling runs, then `executeIntermissionHalt` emits `round_intermission` with the answer and runs a 3-second (SZC) or 5-second (other modes) intermission before the next round.
6. **Persistence and cleanup:** `terminateMatchConcludes` adds positive scores to `users.score` (`UPDATE users SET score = score + ? WHERE username = ? AND is_suspended = 0`), emits `game_over`, clears timers, and deletes the room. Explicit leave (`player_leave_match`) marks the scoreboard entry as left, zeroes an SZC score, and if no other sockets remain persists positive scores and deletes the room. When the last socket in an active match disconnects, the server likewise persists positive scores before deleting the room. Queue disconnects remove the player from the waiting room; empty public rooms are deleted immediately, while empty custom waiting rooms get a 30-second grace period.

```text
Browser page/API  --HTTP-->  Express routes.js  -->  libSQL database
       |                             |
       +--Socket.IO--> socketHandler.js --> gameCore.js --> modes/mode0..4.js
                                              |
                                              +--> persists scores at match end / all-left
```

## Invariants

- The server, not the browser, decides the hidden word, accepted guesses, round clock, scores, and payouts for room matches. Client messages are treated as submissions or strokes, never authoritative score changes.
- A room's scores are persisted before it is removed on normal match end or when all players leave/disconnect (except queue entry before a match starts, where no scores exist).
- A player must have both a valid signed `mt_user_id` session for a non-suspended account and a valid room membership/cookie to receive room state; `requireAuth` pages redirect unauthorized users to `/`.
- Mode player caps and round counts come from `MODE_LIMITS` and `ROUND_LIMITS` in `config.js`: mode 0/1 = 6, mode 2/3 = 4, mode 4 = 2; rounds = 12/6/8/4/5 respectively.
- A public queue needs at least 3 players to start when its 120-second timer expires; a filled room can start earlier, and SZC starts the moment a second player joins.
- The landing page has no invitation gate: any visitor who can reach the server can load `/` and register a valid username. Only invalid/profane/duplicate usernames, suspended accounts, and banned devices are refused.
- Required environment variables must be present at boot: `DATABASE_URL`, `DATABASE_AUTH_TOKEN`, and `COOKIE_SECRET`. Missing values throw and prevent startup.
- `README.md`'s inline intro is an opaque 1920x1080 WebP with 676 full-canvas 17 ms frames and cache key `?v=8`; the five rail tiles share the 343x126 RGBA mask and `?v=2`. The landing intro in `index.html` remains a one-play auto-fade canvas/DOM overlay.

## Failure modes

| Failure | Symptom | Detection | Recovery |
|---|---|---|---|
| Missing `DATABASE_URL` or `DATABASE_AUTH_TOKEN` | Process throws `Missing DATABASE_URL or DATABASE_AUTH_TOKEN...` before listening | Process exits at startup / console error | Set both environment variables (and `COOKIE_SECRET`) from the deployment environment; see `env.example`. |
| Missing `COOKIE_SECRET` | `config.js` throws `Missing COOKIE_SECRET...` when required | Process exits at startup | Set `COOKIE_SECRET` to a private value; do not commit it. |
| Database connection or schema failure | Console logs `Database boot failed:` and the server never reaches `server.listen` | Startup logs / health check fails | Verify database URL/token/network and libSQL compatibility; restart. |
| Public queue expires with fewer than 3 players | Waiting players receive `redirect_to_lobby` with "Not enough players to start match." Room is deleted | Queue timer reaches 0 with `players.length < 3` | Expected behavior; rejoin a queue or use a private room with 2+ ready players. |
| All players leave or disconnect mid-match | Room is deleted after positive scores are persisted (SZC leaver/disconnector score is zeroed); remaining clients receive `game_over` only through normal termination, otherwise the room is gone | Socket `disconnect`/`player_leave_match` checks active sockets; logs `Room Purged` | Rejoin lobby; active room links redirect to lobby if the room expired. |
| Stale room cookie or expired room | `join_match` rejects and emits `redirect_to_lobby` ("Room expired." or "This match has already started!") | Server logs and emitted reason | Return to the lobby and create/join a room again. |
| Process restart during matches | In-memory rooms, timers, `userCache`, and solo anti-replay state are lost; unfinished matches disappear | Server restart / missing rooms | Accounts and previously persisted scores remain in libSQL; start new matches. |
| Suspended account or banned device | Registration returns 403; login returns 403; pages/APIs redirect or clear cookies; sockets emit `force_device_lock`/`force_logout` | `is_suspended`, `banned_devices`, `checkDeviceBanned` paths | Respect the moderation state; admin/community tooling outside this repo manages bans. |
| Browser animated-image scheduler limit | README intro plays around 34-38 fps on a 60 Hz display instead of 60 fps | Measured cadence in [PERFORMANCE.md](PERFORMANCE.md); no runtime error | Accepted browser limit documented in `GUIDE.md`; not a decode failure. |

## External dependencies

| Dependency | Why it is needed | Version | Risk |
|---|---|---|---|
| Node.js | Runtime for the server and syntax check | 18 or newer (per `README.md` and `AGENTS.md`) | Older Node versions may not support required syntax/APIs. |
| `express` | HTTP routing, JSON/urlencoded bodies, static file serving | `^5.2.1` | Supply-chain and Express 5 behavior changes; pinned lockfile should be used. |
| `socket.io` | Real-time room events and browser client delivery | `^4.8.3` | Socket protocol mismatch if server/client versions drift. |
| `@libsql/client` | Database client compatible with local files and remote libSQL | `^0.18.0` | Remote service availability/auth token needed for hosted DB; database schema is created at boot. |
| `cookie-parser` | Signed cookie parsing for sessions, rooms, and device bans | `^1.4.7` | Cookie secret compromise breaks session/ban integrity. |
| `cors` | Cross-origin access configuration; app currently uses `cors()` with defaults | `^2.8.6` | Allow-all CORS is permissive; do not rely on CORS as an authorization boundary. |
| Bootstrap CSS CDN | Styling on pages (for example `index.html` loads `cdn.jsdelivr.net/npm/bootstrap@5.3.2/...`) | 5.3.2 in page links | CDN outage or version changes degrade styling; pages do not depend on it for server logic. |
| Browser + Chrome animated-image scheduler | Plays README intro and runs pages | User's browser | README intro playback is capped by browser scheduling (~34-38 fps measured on a 60 Hz machine). |

## Security boundaries

- **Open entry vs. authenticated gameplay:** `/`, `/api/auth/check-or-register`, and `/api/auth/login` are reachable without a session. Every lobby/queue/game/solo/profile/room page or API and socket join is gated by a valid signed `mt_user_id` cookie, existence of the user, and `!is_suspended`. There is no invitation or allowlist check; this is an intentional product decision recorded in ADR-0003.
- **Password and key storage:** Custom passwords are stored as `PASS_` plus HMAC-SHA256 keyed by `COOKIE_SECRET` (`hashPassword` in `routes.js`); changing a password overwrites `secret_key`, so a generated `MINE_` key stops working. Generated `MINE_` keys are stored in `users.secret_key` and compared directly on login. `COOKIE_SECRET` is security-critical and must stay private; losing/rotating it invalidates existing signed cookies and password HMACs.
- **Cookies and sessions:** `mt_user_id` and `mt_room_id` cookies are `httpOnly`, signed, `sameSite: 'lax'`, with 7-day and 30-minute lifetimes respectively. Device-ban cookies (`mt_device_ban` signed/httpOnly, `mt_device_ban_client` readable by client code) last one year. The code does not set `Secure`, so production hosting should enforce HTTPS at the edge.
- **Device bans and suspensions:** `banned_devices` rows are loaded into `bannedDeviceIdsSet` at route setup; checks inspect signed/unsigned cookies and the `x-device-lock` header. A banned ID or suspended account is refused during registration, login, page access, API access, and socket use. This is a deterrent, not a strong identity boundary, because cookie/header values can be changed or cleared.
- **Authorization and room isolation:** Room membership is tied to the signed `mt_room_id` cookie plus the user session. The server checks room status, capacity, painter role, and whether a scoreboard entry has left before honoring actions; room state is broadcast to the Socket.IO room. Client-side JS is not trusted for room scores or word answers.
- **Solo practice score API:** `/api/score/update` requires an authenticated non-suspended session but accepts client-supplied positive points from 1-3000 and an optional word with an in-memory per-user anti-replay map. This path trusts the browser for solo practice points, unlike server-evaluated room matches.
- **Static/CORS surface:** `app.use(cors())` allows cross-origin requests and `express.static(path.resolve(__dirname))` serves tracked project files from the repository root after API/page routes. Keep secrets, personal data, admin tools, and private links out of tracked files (`AGENTS.md`); never put credentials in code, docs, or assets.

## Performance characteristics

- The server is a single Node process with in-memory rooms and per-room `setInterval` timers at one-second resolution; it is sized for small community rooms capped at 2-6 players, not for sharded high-volume traffic.
- JSON word/recipe banks are loaded at startup into `config.js` and copied per match into `room.itemPools`, so matches do not read data files per guess and do not mutate the master banks. Completed matches incur one `UPDATE users` query per positive score.
- Room cleanup and timer cancellation are intended to release memory when rooms empty or finish; `userCache` and `bannedDeviceIdsSet` are process-lifetime caches.
- README assets: the inline intro is 6,837,572 bytes (vs. 9,933,198 bytes previously) and decodes in ~23.7 ms median; Chrome's animated `<img>` cadence measured 33.6 fps over a full 12.5 s headless loop and 38.0 fps over 3 s in a visible window on a 60 Hz machine. The five rail tiles are 18,762-21,836 bytes each (lossless RGBA 343x126). Full measurements and methods are in [PERFORMANCE.md](PERFORMANCE.md).

## Testing strategy

- `npm test` runs `scripts/check-syntax.js`, which invokes `node --check` on 13 project JavaScript files (ignoring `node_modules`, `.git`, `assets`, and `recipe_data`). It catches syntax errors only.
- There are no automated unit, integration, browser, or load tests in this repository as of 2026-12-24. Verification for the 2026-12-24 asset work used container parsing, `ffmpeg` decode checks, Pillow/numpy PSNR and alpha checks, and Chrome CDP screencast/decode traces; those methods and numbers are recorded in [PERFORMANCE.md](PERFORMANCE.md) and [WORKLOG.md](WORKLOG.md), while the scratch scripts were removed.
- README integrity is checked by counting `<img>` elements (38), rail anchors (5), confirming the `docs/GUIDE.md` link and zero Markdown tables, and resolving every local asset reference. `git diff --check` checks whitespace before commit.
- Runtime behavior of accounts, rooms, disconnects, and modes was checked by source review of `routes.js`, `socketHandler.js`, `gameCore.js`, and `modes/*.js`; it is not covered by an automated suite.

## Extension points

- **New mode:** Add `modes/modeN.js` implementing the hooks `gameCore.js` calls (`pickRoundTargetWord`, `configureRoundClocks`, `processPlayerGuessSubmission`, optional draw/choice/round-completion hooks), add caps/rounds in `config.js` (`MODE_LIMITS`, `ROUND_LIMITS`), add the mode to `GAME_MODE_URLS` in `gameCore.js` and `socketHandler.js`, add the page/route to `routes.js`, then update `README.md`, `docs/GUIDE.md`, and project-memory docs in the same change.
- **Account or room policy changes:** Keep validation and authorization in `routes.js`/`socketHandler.js` on the server, and update `ARCHITECTURE.md`, `STATE.md`, `DECISIONS.md` (new ADR if a decision changes), and `GUIDE.md` when user behavior changes.
- **README showcase changes:** Update source captures/assets, bump `?v=` query keys in `README.md`, keep the landing intro (`index.html`) and README animation separate (ADR-0004), and record new measurements in `PERFORMANCE.md` and `WORKLOG.md`. Do not add tables or emoji to the README, and do not replace the owner's voice.
- **Gameplay rules:** Put rule logic in `gameCore.js` or the matching `modes/mode*.js` file, never in client-side scoreboard state; server-only scoring is a core invariant.

## Related decisions

- [ADR-0001](DECISIONS.md#adr-0001---use-an-opaque-constant-17-ms-webp-for-the-readme-inline-intro) - Opaque constant-17 ms WebP for the README inline intro
- [ADR-0002](DECISIONS.md#adr-0002---mask-the-five-mode-rail-cards-with-a-shared-rounded-rectangle-alpha-mask) - Shared rounded-rectangle alpha mask for the five mode-rail cards
- [ADR-0003](DECISIONS.md#adr-0003---keep-website-access-open-by-username-registration-with-no-invitation-gate) - Open website access by username registration with no invitation gate
- [ADR-0004](DECISIONS.md#adr-0004---keep-the-landing-page-intro-separate-from-the-readme-looping-animation) - Keep the landing-page intro separate from the README looping animation
