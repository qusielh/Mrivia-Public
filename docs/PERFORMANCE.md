# Performance

- **Profile:** product
- **Status:** working
- **Last verified:** 2026-12-24 @ `80b1ace`
- **Audience:** Maintainers working on README assets, browser playback, or asset size
- **Docs map:** [INDEX.md](INDEX.md)

This file records measured results for the 2026-12-24 README asset work. Measurements were taken on a Windows desktop with a 60 Hz display; the exact CPU, GPU, and Chrome version were not recorded. All scratch scripts, candidate files, captured frames, and browser profiles used for these measurements were deleted after the numbers were recorded here.

## README inline intro (`assets/screenshots/intro/mrivia-intro.webp`)

### Installed asset specification

| Property | Value |
|---|---|
| Canvas | 1920x1080 |
| Format | Animated WebP, opaque VP8, full-canvas frames |
| Frames | 676 |
| Frame duration | 17 ms constant per frame |
| Loop count | 0 (infinite) |
| Total loop duration | 11,492 ms |
| Alpha | None (no `ALPH` chunk) |
| ANMF flags | All 0 (keyframe, no blend/dispose flags set) |
| File size | 6,837,572 bytes |
| SHA-256 | `DCB2CBD3E5F0BDBFCE58D0D4A55C05315679474D36DD5BCBC7F5E6A9EBA4C108` |

The 676 source frames were captured at 60 fps from the live 1920x1080 intro (60 fps source duration 11,267 ms). Because each frame is held 17 ms instead of 16.67 ms, the installed loop is about 1.9% longer than the source capture. The container parse confirmed full-canvas frame rectangles, `ANIM` loop 0, no transparency chunk, and identical 17 ms durations; `ffmpeg` decoded the complete file with exit code 0.

### Quality against source frames

The installed WebP was decoded to RGB24 and compared frame-by-frame with the 676 aligned source PNG frames:

| Metric | Mean | 5th percentile | Minimum |
|---|---|---|---|
| RGB PSNR | 43.93 dB | 43.15 dB | 43.06 dB |
| Luma PSNR | 44.49 dB | 44.03 dB | 43.97 dB |

The installed file was selected for smooth playback, not maximum PSNR. A quality-91b opaque candidate was 11,227,912 bytes and gained less than 2 dB on the aligned PSNR probe while remaining browser-scheduler limited; it was rejected. A quality-50 candidate (6,082,670 bytes) showed no decode speed gain and was rejected.

### Baseline failure of the previous asset

The previous `mrivia-intro.webp` (9,933,198 bytes) stored transparency and blended/delta frames. Chrome's decode path took roughly 719 ms per frame on that file, yielding about 1.5 fps in playback probes. That is why the replacement uses opaque full-canvas keyframes: decode time dropped to a ~24 ms median.

### Decode and playback measurements

- **Decode trace (installed file, headless Chrome, 2 s window):** 67 `ImageDecodeTask` events, 33.7 tasks/s, median inter-task gap 29.1 ms, p90 gap 41.4 ms, decode duration median 23.7 ms, p90 duration 33.4 ms.
- **Headless full-loop screencast (12.5 s window, 420 frames):** 33.6 fps average, inter-frame gaps `{17 ms: 101, 20 ms: 1, 33 ms: 302, 34 ms: 2, 50 ms: 13}`. No gaps of 67 ms or longer.
- **Visible plain Chrome window (3 s sample, 114 frames, 3003 ms wall):** 38.0 fps average, gaps `{17 ms: 55, 33 ms: 50, 39 ms: 1, 44 ms: 1, 50 ms: 6}`.
- **Alternating 16/17 ms timing candidate (rejected):** roughly 23.8-25.8 fps with 50 ms and 67 ms gaps; constant 17 ms was the only timing that held a steady loop without long stalls.

### Interpretation

Chrome's animated `<img>` scheduler quantizes to display refresh intervals (about 16.7 ms on a 60 Hz screen) and, for an animated 1920x1080 image, paces playback at roughly 34-38 fps by alternating 17 ms and 33 ms gaps. The 23.7 ms decode duration fits under a 33 ms frame interval, so playback is limited by scheduling/refresh quantization rather than decode cost. This is documented in `docs/GUIDE.md`; a declarative GitHub README image cannot use a canvas or video playback path to bypass the image scheduler. The landing-page intro in `index.html` is a separate canvas/DOM overlay using `requestAnimationFrame` and was not modified by this work.

## Mode-rail tiles (`assets/screenshots/modes/rail-*.webp`)

The five rail tiles are lossless RGBA WebP images cropped from 357x128 RGB captures to 343x126, using crop box `(7, 1, 350, 127)` and a shared rounded-rectangle alpha mask fitted to the neon border: `X0=7.5`, `Y0=1.55`, `X1=349.5`, `Y1=126.55`, corner radius `R=36.0`. The mask was rendered at 8x supersampling and downsampled with LANCZOS.

| File | Mode | Size | Bytes |
|---|---|---|---|
| `rail-classic.webp` | Classic Mrivia | 343x126 RGBA | 20,744 |
| `rail-pixelary.webp` | Pixelary | 343x126 RGBA | 19,438 |
| `rail-recipe.webp` | Recipe Guess | 343x126 RGBA | 20,608 |
| `rail-minele.webp` | Minele | 343x126 RGBA | 18,762 |
| `rail-szc.webp` | SZC Duel | 343x126 RGBA | 21,836 |

Alpha verification for every tile: alpha range 0-255, value 0 at all four corners, value 137 at all four straight-edge midpoints, and 93.29% of pixels fully opaque (the interior card plus border). The old lossy RGB tiles were 6,182-7,604 bytes each; the larger lossless RGBA files are the cost of keeping exact interior pixels and anti-aliased rounded edges. The prototypes and final tiles were composited on white and dark backgrounds and inspected at zoom to confirm that no dark rectangular corners remained.

## Reproducing these checks

For a future intro rebuild, capture the 676 full-canvas PNG frames at 1920x1080/60 fps, encode an opaque full-canvas animated WebP with constant 17 ms frame durations, and verify all of the following before replacing the asset:

1. Parse RIFF/WebP chunks to confirm `VP8X`, `ANIM` loop 0, 676 `ANMF` frames, full-canvas bounds, no `ALPH`, all flags 0, and all frame durations 17 ms.
2. Decode the full file with `ffmpeg -v error -i <file> -f null -` and require exit code 0.
3. Decode to RGB24 in Python (Pillow/numpy or a raw pipe) and compute aligned RGB and luma PSNR against the 676 source frames.
4. Run a full-loop Chrome CDP screencast and decode trace to measure cadence, gaps, and `ImageDecodeTask` durations; record the browser version and hardware this time.
5. Bump the `?v=` cache key in `README.md`, update this file and `WORKLOG.md`, and delete any capture/candidate scratch afterward.

For rail tiles, re-fit the mask to the source border contour, apply identical geometry to all five modes, verify corner/edge alpha values and lossless RGBA output, inspect composites on white and dark backgrounds, and bump the rail `?v=` cache keys in `README.md`.

## Related decisions

- [ADR-0001](DECISIONS.md#adr-0001---use-an-opaque-constant-17-ms-webp-for-the-readme-inline-intro) - Opaque constant-17 ms WebP for the README inline intro
- [ADR-0002](DECISIONS.md#adr-0002---mask-the-five-mode-rail-cards-with-a-shared-rounded-rectangle-alpha-mask) - Shared rounded-rectangle alpha mask for the mode-rail cards
