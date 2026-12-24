# Releases

Newest first. Each tagged release entry matches a tag and records its commit range. Docs map: [INDEX.md](INDEX.md).

## v1.0.0 - 2026-11-30

- **Tag:** annotated tag `v1.0.0`, message `v1.0.0 clean source release`, pointing to `180c2452d4a09eb2b5ed9b8b5ccfe2d6587435f0` (`fix: normalize sakura background and manifest icons`).
- **Commits:** 37 commits reachable from the tag, starting at `a3d4dce` (2026-11-02, `chore: initialize project scaffold`) and ending at `180c245` (2026-11-30). Exact commit list: `git log --reverse --oneline v1.0.0`.
- **Changes:** First tagged release of the playable Mrivia source. Includes the environment-only server bootstrap and libSQL adapter, account/session/room/matchmaking routes, Socket.IO room handler and shared round lifecycle, Classic Mrivia, Pixelary, Recipe Guess, Minele, and SZC Duel mode handlers and pages, classic and Bloom lobbies, Minele and SZC solo pages, profanity filter, static data banks, PWA manifest and icons, assets, README/setup guide and gallery, ISC license, and the JavaScript syntax-check test.
- **Breaking changes / migration:** None; first release.
- **Verification:** Release-time test output was not recorded in project docs. At current HEAD on 2026-12-24, `npm test` passes for 13 JavaScript files and `git diff --check` is clean.
- **Known issues:** None recorded at the tag. Later fixes after the tag (README intro playback and rail-card trimming) are listed under Unreleased below; they do not change the tag.
- **Docs updated:** `README.md`, `docs/STATE.md`, `docs/RELEASES.md` (project memory initialized 2026-12-24).
- **Rollback:** None; this is the first tagged release and there is no earlier tag to roll back to. Restore the previous commit with git if a deployment must be reverted.

## Unreleased on `main` since v1.0.0

- **State:** 20 commits after `v1.0.0` through `80b1ace` (2026-12-16 to 2026-12-24), plus the project-memory docs commit that adds this file. `package.json` version remains `1.0.0`; no new version bump or tag has been created.
- **Summary of changes:** README showcase rebuilt and rewritten in the owner's voice (`aa441cb` through `5dffb9d`), landing-intro looping experiment reverted to the one-play auto-fade (`6bbf2c5`), README inline intro rebuilt as a smooth-looping opaque WebP (`9a71b22`), five mode-rail cards trimmed to rounded RGBA tiles (`80b1ace`), and project memory initialized.
- **Exact range:** `git log --oneline v1.0.0..main` (includes documentation-only commits).

## Release process

Releases are promoted from `main` by updating the version and `RELEASES.md`, running `npm test` and `git diff --check`, tagging the release commit, and pushing the tag without moving an existing published tag or asset. See the `dev-prod-flow` skill for the full procedure. No release is currently in preparation.
