# Decisions

Append-only. One entry per decision. Supersede, never delete. Docs map: [INDEX.md](INDEX.md).

## ADR-0001 - Use an opaque constant-17 ms WebP for the README inline intro

- **Date:** 2026-12-24
- **Status:** accepted
- **Supersedes:** none
- **Context:** The README showed the full intro as an inline animated image at native 1920x1080 in a continuous loop. The previous WebP stored transparency and delta/blended frames; Chrome decoded it at roughly 719 ms per frame (about 1.5 fps), so the animation was unusably slow. The replacement had to stay full-canvas with no crop or blur, remain opaque WebP, loop seamlessly, and use only declarative README markup.
- **Options considered:**
  1. Keep alpha/delta WebP or rebuild it at high quality - pros: smaller files and frame-blending compression; cons: Chrome's blended decode path costs roughly 719 ms per frame (~1.5 fps), which makes playback unusable; cost: 9.93 MB for the old file and severe frame stalls.
  2. Opaque VP8 WebP quality 75 with alternating 16/17 ms durations - pros: nominal 60 fps timing; cons: measured only 23.8-25.8 fps with 50-67 ms stalls; cost: still ~6.8 MB.
  3. Opaque VP8 WebP quality 75 with a constant 17 ms duration - pros: 6,837,572 bytes, ~23.7 ms median decode, 33.6 fps over a full headless loop and 38.0 fps in a visible 3 s sample with mostly 17/33 ms gaps and no 67 ms+ stalls; cons: RGB PSNR is 43.93 dB mean rather than visually lossless, and Chrome still schedules an animated `<img>` below 60 fps; cost: about 4.8 s of capture/encoding iteration and scratch testing.
  4. Opaque quality 50 - pros: smaller candidate; cons: no decode speed gain and lower fidelity; cost: rejected after measurement.
  5. Opaque quality 91b - pros: less than 2 dB higher PSNR on the aligned probe; cons: 11.2 MB (over 60% larger) for a small gain and no smoothness improvement; cost: rejected.
- **Decision:** Ship a 676-frame, 1920x1080, opaque full-canvas VP8 WebP at quality 75, with every frame a keyframe (ANMF flags 0), no `ALPH` chunk, loop count 0, and a constant 17 ms duration per frame (11,492 ms total). Keep the landing-page intro separate.
- **Why:** Constant 17 ms duration gave the best verified playback cadence in Chrome, avoiding the scheduler stalls seen with alternating durations; opaque full-canvas frames removed the slow blended decode path. The extra size of quality 91 was not justified for a marginal PSNR gain.
- **Consequences:** The README cache key moved to `?v=8`. The loop plays about 1.9% slower than the 60 fps source (11,492 ms versus 11,267 ms) because 676 frames at 17 ms replace 676 frames at 16.67 ms. Chrome still caps animated `<img>` cadence around 34-38 fps on a 60 Hz screen; `GUIDE.md` documents that browser limit so future contributors do not mistake it for a decode bug. Any future animation on GitHub READMEs faces the same scheduler.
- **What would change our mind:** Chrome improving its animated-image scheduler or blended WebP decode cost, GitHub supporting a different animation/video element whose playback is not scheduler-capped, or a source that genuinely needs higher fidelity at the cost of a much larger file.
- **Evidence:** Commit `9a71b22`; `assets/screenshots/intro/mrivia-intro.webp`; `docs/PERFORMANCE.md`; `docs/GUIDE.md`; measurements from Chrome CDP screencast/decode traces, WebP container inspection, and `ffmpeg` full decode.

## ADR-0002 - Mask the five mode-rail cards with a shared rounded-rectangle alpha mask

- **Date:** 2026-12-24
- **Status:** accepted
- **Supersedes:** none
- **Context:** The five rail mode cards under the README intro were captured as 357x128 RGB images with the dark lobby background filling the area outside the rounded neon border. On the white README page they appeared as dark rectangular boxes. Classic, Pixelary, and Recipe made the issue most obvious, and Minele and SZC had the same defect. The images must remain static web assets usable in GitHub Markdown and keep the original rounded border and glow.
- **Options considered:**
  1. Keep the existing rectangular RGB tiles - pros: no work; cons: dark corner/edge backdrop remains and looks like a box on the white page; cost: visual defect persists.
  2. Crop only to a smaller rectangle - pros: simple; cons: dark corner triangles remain outside the rounded border; cost: still visibly wrong.
  3. Apply CSS `border-radius` or `overflow: hidden` in a wrapper - pros: no image edits; cons: GitHub README strips/ignores page CSS and cannot mask arbitrary Markdown images, and the dark pixels under the corners would still be in the file; cost: not portable.
  4. Recreate the cards in pure CSS or vector art - pros: crisp scaling; cons: loses the original glow, typography, and captured appearance; cost: high effort and visual drift.
  5. Crop to the border's outer bounds and apply a fitted RGBA alpha mask in lossless WebP - pros: keeps all original interior pixels and the anti-aliased border curve, composites cleanly on light and dark backgrounds, same geometry on all five tiles; cons: lossless RGBA files are larger than the earlier lossy RGB files; cost: 18.8-21.8 KB per tile (about 103 KB total).
- **Decision:** For all five rail tiles, crop 357x128 sources with `(7,1,350,127)` to 343x126, mask with a rounded rectangle fitted to the border (`X0=7.5`, `Y0=1.55`, `X1=349.5`, `Y1=126.55`, `R=36.0`) rendered with 8x supersampling and LANCZOS downsampling, and save as lossless RGBA WebP. Update the README references to `?v=2`.
- **Why:** The mask removes only the surplus dark backdrop outside the rounded outline while preserving the original border pixels and anti-aliased curve. Applying it to all five tiles keeps the rail consistent even though three tiles were the most visible examples.
- **Consequences:** The five tiles are slightly smaller than the source captures (343x126 instead of 357x128) and render at width 19% with matching size across the row. The files are larger than the old lossy tiles because alpha and lossless encoding are required for clean edges; this is acceptable for five small images. Alpha is 0 at corners, 137 at straight-edge midpoints, and 93.29% of the tile is fully opaque.
- **What would change our mind:** Source captures exported directly with transparent backgrounds, a shared sprite sheet that reduces total bytes, or a presentation surface that supports CSS masking so the asset does not need embedded alpha.
- **Evidence:** Commit `80b1ace`; all five `assets/screenshots/modes/rail-*.webp` files; `docs/PERFORMANCE.md`; `docs/GUIDE.md`; alpha and composite inspection on white and dark backgrounds.

## ADR-0003 - Keep website access open by username registration with no invitation gate

- **Date:** 2026-12-24
- **Status:** accepted
- **Supersedes:** none
- **Context:** The owner wants anyone who has the website URL to be able to visit and try Mrivia without an invitation or permission. The repository already implements an open landing page and a username-based registration endpoint, so the question was whether to add an allowlist/invite gate or preserve and document the open model.
- **Options considered:**
  1. Add invitation codes or an allowlist before the landing page - pros: limits who can join; cons: contradicts the stated goal that anyone with the URL can try it and would require invitation distribution and storage; cost: new gate logic and user friction.
  2. Keep open username registration with optional password/key and rely on suspension and device bans for abuse - pros: matches README's "pick a username and you're in" flow, needs no invite management, allows immediate play; cons: anyone reaching the server can create accounts, so abuse response depends on bans/suspensions; cost: moderation and device-ban maintenance.
  3. Require a manual account created by an admin - pros: strongest access control; cons: admin tools are intentionally excluded from this repository and the owner does not want a permission gate; cost: new admin surface and support load.
- **Decision:** Preserve the existing open access model: public landing page, `POST /api/auth/check-or-register` auto-registration for valid non-profane usernames, signed session cookies, and only suspended-account or banned-device refusals. Do not add an invitation gate.
- **Why:** It directly matches the owner's requirement and existing README description. It keeps the repository free of admin/invite tooling while retaining the two abuse controls already implemented (`is_suspended` and `banned_devices`).
- **Consequences:** Anyone who can reach the running server can try the game without permission. Public exposure is controlled at deployment time: default `HOST=127.0.0.1` is local-only, while public hosting requires setting `HOST` or fronting the server with reachable networking. Device bans rely on a signed cookie/client token and a RAM-loaded banned-ID set, so they deter casual abuse but are not a strong identity boundary. Live hosting rules outside this repository could still add a gate; that cannot be verified from source.
- **What would change our mind:** Sustained abuse or capacity pressure that makes open registration untenable, or an owner decision to change the public access policy. Even then the gate should live in deployment/community infrastructure if it is not core gameplay.
- **Evidence:** `server.js` (open static/routes, `HOST` default `127.0.0.1`), `routes.js` (`/`, `/api/auth/check-or-register`, `requireAuth`, suspension/device-ban checks), `socketHandler.js` (room join checks cookies/suspension/capacity only), `README.md` line 13, and `docs/GUIDE.md` account section; GitHub API metadata check on 2026-12-24 showed a public repository with no Pages deployment and an empty homepage.

## ADR-0004 - Keep the landing-page intro separate from the README looping animation

- **Date:** 2026-12-24
- **Status:** accepted
- **Supersedes:** none
- **Context:** The README now displays the full intro as a continuously looping inline animation. The landing page has its own cinematic overlay with a one-play auto-fade to sign-in (and a click-to-skip plus an Intro ON/OFF toggle stored in `localStorage`). A previous experiment made the landing intro loop until skipped, then commit `6bbf2c5` restored the one-play auto-fade; the README change must not silently change that behavior.
- **Options considered:**
  1. Make the landing page match the README loop - pros: visual parity; cons: changes the intended sign-in experience, delays users who expect the intro to fade into sign-in, and was already reverted in `6bbf2c5`; cost: extra code and behavior regression.
  2. Leave `index.html` untouched and document that only the README copy loops - pros: preserves the landing experience and the owner's prior revert; cons: README and site behave differently, which must be explained; cost: none in code, one paragraph in `GUIDE.md`.
- **Decision:** The README inline intro loops continuously; the landing-page intro keeps its existing one-play auto-fade and skip/toggle behavior. Do not modify `index.html` intro logic for README showcase changes.
- **Why:** The landing intro is a transition into sign-in, while the README animation is a showcase preview. Commit `6bbf2c5` already established the owner's preference for the one-play behavior on the site.
- **Consequences:** `docs/GUIDE.md` must keep explaining the difference, and future README intro work must only change the asset/cache key, not the landing overlay. The landing-page intro remains canvas/DOM-driven rather than an `<img>`, so the README scheduler cap does not apply to it.
- **What would change our mind:** An explicit owner request to change the landing intro behavior, or a redesign that replaces the landing overlay with a different medium.
- **Evidence:** `index.html` (`intro-screen-overlay`, `toggleIntroPreference`, `skipIntroDirectly`, one-play auto-fade timer), commit `6bbf2c5` (`revert(intro): restore the landing intro's one-play auto-fade`), `README.md` line 7, and `docs/GUIDE.md` "The intro" section.
