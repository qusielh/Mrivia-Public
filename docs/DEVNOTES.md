# Development Notes

The cleanup map. Every experiment, temporary path, and piece of bloat is listed here with a removal condition. If it is not listed, it will be forgotten. Docs map: [INDEX.md](INDEX.md).

## Experiments

None active. The intro encode/cadence candidates and rail-card mask prototypes tested during the 2026-12-24 session were scratch files outside the repository; their results are recorded in [PERFORMANCE.md](PERFORMANCE.md) and [DECISIONS.md](DECISIONS.md), and the scratch files were removed on 2026-12-24.

## Bloat inventory

| Item | Origin | Why it is still here | Removal condition |
|---|---|---|---|
| `assets/screenshots/intro/mrivia-intro.mp4` (683,167 bytes) | Earlier intro/screenshot history (`git log -- assets/screenshots/intro/mrivia-intro.mp4`) | No tracked HTML, JavaScript, JSON, README, or guide file references it as of 2026-12-24, and the landing page uses the canvas/DOM intro rather than this file. It was not deleted because its purpose outside the repository (for example, an external post or fallback copy) is unconfirmed and it may be owner-created. | Owner confirms it is not used by an external page, fallback, or video source; then delete it in a dedicated asset commit and verify no references remain. |

## TODO / FIXME

No tracked source comments contain TODO, FIXME, XXX, or HACK as of 2026-12-24. The only match for "xxx" is a word in `profanity_list.txt`, not a task marker.

## Not for production

- `.env`, `.env.*` other than `.env.example`, tokens, database URLs, cookie secrets, logs, and `tmp/` scratch files must never be committed. `.gitignore` ignores these paths; `tmp/` was added on 2026-12-24.
- No admin pages, payment or blockchain flows, personal pages, social links, or invented community names belong in this repository (see `AGENTS.md`).
- No live deployment URL or hosting configuration is recorded in this repository; do not add personal hosting identifiers or secrets to tracked docs.

## Cleanup log

- 2026-12-25 - Removed the temporary `%TEMP%\opencode-upload-probe.bin` files used for upload-speed checks. The successful HTTPS push needed no deploy key or SSH key files, so none were created.
- 2026-12-24 - Removed the session scratch directory `%TEMP%\opencode\mrivia-play-check` (intro/rail candidate WebPs, captured frames, video/audio probes, screenshots, and probe scripts) because all measurements and decisions were recorded in `docs/PERFORMANCE.md`, `docs/DECISIONS.md`, and `docs/WORKLOG.md`. Also removed the leftover `%TEMP%\opencode-cast-profile-*` Chrome profile directories created by earlier probe runs. Verified that the scratch directory and profile directories no longer exist and that no Chrome or Node probe processes matching `mrivia-play-check` or `opencode-*profile` remain.
- 2026-12-24 - Added `tmp/` to `.gitignore` so future project-local scratch stays untracked and easy to clean.
