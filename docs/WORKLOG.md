# Worklog

Newest first. Append-only. Never rewrite history. One entry per meaningful change. Docs map: [INDEX.md](INDEX.md).

## 2026-12-25 - Publish the intro, rail, and project-memory commits to origin

- **Goal:** Bring `origin/main` up to date with local `main` after the 2026-12-24 intro, rail-card, and project-memory work.
- **Changes:** Pushed commits `9a71b22`, `80b1ace`, and `9a03e5e` to `origin/main` over HTTPS with HTTP/1.1, then recorded the publication in `docs/STATE.md` and `docs/INDEX.md`. No code, asset, or runtime configuration changed.
- **Why:** Earlier HTTPS attempts using HTTP/1.1, HTTP/2, and chunked transfer all failed with HTTP 408 while the upload link ran at roughly 25-37 KB/s and the 6.36 MB pack could not finish. Once the upload speed recovered to about 203 KB/s, a normal HTTP/1.1 push completed. The approved temporary deploy-key fallback was not needed, so no SSH key or deploy key was created.
- **Files:** `docs/WORKLOG.md`, `docs/STATE.md`, `docs/INDEX.md`, `docs/DEVNOTES.md`.
- **Commits:** Worklog/publication docs commit following `9a03e5e` (confirm with `git log -- docs/WORKLOG.md`).
- **Verification:** Push output moved `main` from `4292cb2` to `9a03e5e`; `git ls-remote origin refs/heads/main` returned `9a03e5e2b0a065c4b0bf1171252c61f0116f3442`, matching local `HEAD`; `git status -sb` showed `## main...origin/main`; `npm test` passed for 13 JavaScript files; `git diff --check` was clean. Temporary upload probes were deleted, session scratch and cast-profile directories were absent, and no probe Chrome or Node processes remained.
- **Follow-ups:** Verify a live public deployment when a deployment URL and hosting configuration are available; none is recorded in this repository.
- **Source:** direct [verified]

## 2026-12-24 - Initialize project memory and document verification state

- **Goal:** Make the current state, decisions, measurements, and cleanup obligations durable in the repository instead of leaving them in session context.
- **Changes:** Created `docs/INDEX.md`, `docs/STATE.md`, `docs/WORKLOG.md`, `docs/DECISIONS.md`, `docs/DEVNOTES.md`, `docs/ARCHITECTURE.md`, `docs/RELEASES.md`, and `docs/PERFORMANCE.md`; added `tmp/` to `.gitignore`; added a documentation map, current focus, and verification section to `AGENTS.md`; added a maintainer-index link to `docs/GUIDE.md`.
- **Why:** The global working agreement requires project-local memory so state, rationale, and verification survive session boundaries. The docs use the `product` profile because this is the public Mrivia game repository with versioned releases.
- **Files:** `docs/INDEX.md`, `docs/STATE.md`, `docs/WORKLOG.md`, `docs/DECISIONS.md`, `docs/DEVNOTES.md`, `docs/ARCHITECTURE.md`, `docs/RELEASES.md`, `docs/PERFORMANCE.md`, `docs/GUIDE.md`, `AGENTS.md`, `.gitignore`.
- **Commits:** Project-memory docs commit following code commits `9a71b22` and `80b1ace` (confirm with `git log -- docs/INDEX.md`).
- **Verification:** `npm test` reported `Syntax check passed for 13 JavaScript files.`; `git diff --check` was clean; README integrity check found 38 images, 5 rail anchors, the `docs/GUIDE.md` link, 0 tables, and 0 missing local media references; every new doc link was checked. No secrets, absolute local paths, or personal identifiers were added to tracked docs.
- **Follow-ups:** Push `main` to `origin/main` and verify the remote ref; verify a live deployment URL when one is available.
- **Source:** direct [verified]

## 2026-12-24 - Trim dark surround from the five mode rail cards

- **Goal:** Remove the surplus dark rectangular background around each mode card in the README rail while keeping the glowing rounded border, its anti-aliased curve, and consistent tile geometry across all five modes.
- **Changes:** Replaced all five `assets/screenshots/modes/rail-*.webp` files (Classic, Pixelary, Recipe, Minele, SZC) with 343x126 RGBA lossless WebP tiles cropped from the original 357x128 RGB captures. Each tile applies the same 8x-supersampled rounded-rectangle mask fitted to the border (`X0=7.5`, `Y0=1.55`, `X1=349.5`, `Y1=126.55`, `R=36.0`, crop `(7,1,350,127)`), keeping interior pixels and the anti-aliased edge intact. Added `?v=2` cache keys to the five rail image references in `README.md` and documented the crop and mask in `docs/GUIDE.md`.
- **Why:** The captures carried the dark lobby backdrop into the corners, so on the white README page every mode looked like a dark box and the defect was most visible on Classic, Pixelary, and Recipe. Trimming all five keeps the row visually consistent. A CSS mask would not work in GitHub Markdown, a plain rectangular crop would leave dark corner triangles, and recreating the cards would lose the original glow and typography.
- **Files:** `assets/screenshots/modes/rail-classic.webp`, `assets/screenshots/modes/rail-pixelary.webp`, `assets/screenshots/modes/rail-recipe.webp`, `assets/screenshots/modes/rail-minele.webp`, `assets/screenshots/modes/rail-szc.webp`, `README.md`, `docs/GUIDE.md`.
- **Commits:** `80b1ace` (`fix(assets): trim dark surround from the mode rail cards`).
- **Verification:** All five files reopen as 343x126 RGBA WebP with alpha range 0-255, alpha 0 at all four corners, alpha 137 at all four edge midpoints, and 93.29% fully opaque pixels; bytes are 20,744 (Classic), 19,438 (Pixelary), 20,608 (Recipe), 18,762 (Minele), and 21,836 (SZC). Mask prototypes were composited on white and dark backgrounds and inspected at zoom; README integrity checks and `npm test` passed.
- **Follow-ups:** None.
- **Source:** direct [verified]

## 2026-12-24 - Rebuild the README inline intro for smooth opaque playback

- **Goal:** Make the README inline intro genuinely smooth in a continuous loop at native 1920x1080 without cropping or blurring, while keeping the landing-page intro unchanged.
- **Changes:** Replaced `assets/screenshots/intro/mrivia-intro.webp` with a 676-frame, 1920x1080, opaque full-canvas VP8 WebP encoded at quality 75 (6,837,572 bytes), with every frame held for 17 ms (11,492 ms loop). Bumped the README intro cache key to `?v=8` and documented the format, timing, measured browser cadence, and landing-page separation in `docs/GUIDE.md`.
- **Why:** The previous alpha/delta WebP decoded at roughly 719 ms per frame (about 1.5 fps) in Chrome. Opaque full-canvas frames decode in roughly 24 ms median; a constant 17 ms duration avoided the 50-67 ms stalls produced by alternating 16/17 ms timing. Quality 50 gave no decode gain, and quality 91 produced an 11.2 MB file for less than 2 dB of PSNR gain. Details are in ADR-0001 and `docs/PERFORMANCE.md`.
- **Files:** `assets/screenshots/intro/mrivia-intro.webp`, `README.md`, `docs/GUIDE.md`.
- **Commits:** `9a71b22` (`fix(assets): rebuild the inline intro for smooth opaque playback`).
- **Verification:** WebP container parse confirmed 1920x1080 canvas, 676 full-canvas ANMF frames, `ANIM` loop 0, no `ALPH` chunk, flags 0 on every frame, and 17 ms duration on every frame. `ffmpeg` decoded the full file with exit code 0. Full-frame RGB PSNR against the 676 source frames averaged 43.93 dB (minimum 43.06 dB); luma averaged 44.49 dB (minimum 43.97 dB). Headless Chrome played a 12.5 s loop at 33.6 fps with gaps `{17:101, 20:1, 33:302, 34:2, 50:13}`; a visible plain Chrome window measured 38.0 fps over 3 s with gaps `{17:55, 33:50, 39:1, 44:1, 50:6}`; a CDP decode trace measured 33.7 tasks/s with 23.7 ms median duration. `npm test` passed for 13 JavaScript files.
- **Follow-ups:** Chrome's animated `<img>` scheduler remains capped around 34-38 fps on a 60 Hz display; documented as a browser limit rather than a decode defect.
- **Source:** direct [verified]

## 2026-12-24 - Confirm whether website access requires an invitation

- **Goal:** Determine whether someone who has the Mrivia website URL can visit and try the game without an invitation or permission.
- **Changes:** No runtime code changes. Findings were recorded in `docs/STATE.md`, `docs/ARCHITECTURE.md`, and ADR-0003 in `docs/DECISIONS.md`.
- **Why:** The question sits between source behavior and hosting behavior, so the investigation separated what the repository code guarantees from what requires a deployed URL to verify.
- **Findings:** The landing route `/` is served without authentication. `POST /api/auth/check-or-register` creates an account for any valid, non-profane, unused username (3-16 letters, numbers, single spaces, or underscores), with either an optional custom password or a generated `MINE_` key, and sets the signed `mt_user_id` cookie. All lobby, queue, game, profile, room, and solo routes require only a valid session for a non-suspended user; `socketHandler.js` checks cookies, suspensions, room state, and capacity but has no invite or allowlist check. The only access refusals are invalid/profane/duplicate usernames, suspended accounts (`is_suspended`), and banned device IDs/cookies (`banned_devices` / `mt_device_ban`). The server defaults to `HOST=127.0.0.1` and `PORT=5000`, and the repository contains no live deployment URL or hosting configuration. GitHub API metadata on 2026-12-24 showed a public repository with GitHub Pages disabled and an empty homepage.
- **Files:** `server.js`, `routes.js`, `socketHandler.js`, `docs/STATE.md`, `docs/ARCHITECTURE.md`, `docs/DECISIONS.md`.
- **Commits:** Documentation-only findings included in the project-memory docs commit (no code commit).
- **Verification:** Source inspection of `server.js`, `routes.js`, `socketHandler.js`, and `gameCore.js`; GitHub API repository metadata check. The live deployed site was not reachable or known from the repository, so hosted hosting rules remain unverified.
- **Follow-ups:** Confirm the deployed site from its live URL when that URL is available; see `docs/STATE.md` next actions.
- **Source:** direct [verified for repository code; unknown for hosted deployment]

## Backfilled history

None yet - project memory was initialized on 2026-12-24 after earlier work was already recorded in git commits (initial scaffold on 2026-11-02 through the v1.0.0 tag on 2026-11-30 and later README/intro commits through 2026-12-23). Those commits are not reconstructed here; use `git log` for the exact sequence.
