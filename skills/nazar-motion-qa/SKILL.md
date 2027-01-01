---
name: nazar-motion-qa
description: Audit scroll-reveal animations, parallax shifts, GSAP/Lenis wheel scrolling, custom cursor followers, magnetic buttons, hover spotlights, and 3D tilt effects using nazar motion (real CDP mouseMoved and mouseWheel events), stitched filmstrip.png storyboards, tracked element deltas, active animations, rAF frame gaps, and stuck opacity:0 reveal detection.
---

# Nazar Motion, Scroll & Cursor QA

Use this skill whenever a website or build includes scroll-triggered reveals (`.reveal`, AOS, GSAP ScrollTrigger, Lenis), parallax layers, sticky transforms, custom cursor followers, magnetic buttons, spotlight cards, or interactive mouse-driven animations.

## Core Rule
Static screenshots cannot prove animations trigger or cursors follow. Always sweep the page with **real CDP input events** (`nazar motion` / `nazar_motion`), visually inspect `filmstrip.png`, and check `motion.json` deltas.

## Step-by-Step Workflow

### 1. Run Scroll-Reveal & Parallax Sweep
Use MCP `nazar_motion` (`include_images: true` — size-guarded) or CLI:

```sh
nazar motion <URL> \
  --mode scroll \
  --frames 6 \
  --step-delay-ms 250 \
  --wait-idle \
  -o .nazar/motion-scroll \
  --json
```

- Pass `--track "<SELECTOR>"` (e.g. `--track "#hero-title"` or `--track ".reveal"`) to record exact `x`, `y`, `opacity`, and `transform` at every keyframe.
- Pass `--mobile` to verify mobile scroll behavior on `390x844`.
- Pass `--reduced-motion` to verify animations degrade gracefully for `prefers-reduced-motion: reduce`.

### 2. Run Custom-Cursor & Hover-Tracking Sweep
```sh
nazar motion <URL> \
  --mode mouse \
  --frames 5 \
  --from-x 180 --from-y 220 \
  --to-x 1120 --to-y 620 \
  --track ".custom-cursor" \
  --step-delay-ms 220 \
  -o .nazar/motion-cursor \
  --json
```

- Want both in one run? Use `--mode both --frames 8`.
- For targeted mouse interactions before a static screenshot/crop (e.g., triggering a hover spotlight or Lenis scroll position), use `--actions` with real CDP events:
  ```sh
  nazar capture <URL> \
    --actions '[{"kind":"move","selector":".tilt-card"},{"kind":"wheel","y":600}]' \
    --selector ".tilt-card" \
    -o .nazar/tilt-check --json
  ```

### 3. Inspect `filmstrip.png` & `motion.json`
Always read `.nazar/motion-*/filmstrip.png` AND check every metric in `motion.json`:

- **Stuck invisible sections:** `stuck_hidden_count == 0`. If `stuck_hidden_selectors` is non-empty, an `IntersectionObserver` / `.reveal` element stayed at `opacity: 0` inside the viewport (common bug when threshold is too high or observer fires late).
- **Did scroll animation actually run?** Check `max_frame_diff_pct > 0`, `total_scroll_diff_pct > 0`, and (when tracking) `tracked_opacity_changed` / `tracked_transform_changed` / `tracked_moved_px`.
- **Did custom cursor actually follow?** Check `tracked_moved_px > 100` (proportional to the mouse sweep distance) and visually confirm cursor alignment in `filmstrip.png` across frames (no clipping off-screen, no frozen dot at `(0, 0)`).
- **Animation & jank sanity:** Inspect `active_animations_peak`, `max_frame_gap_ms`, and `estimated_fps`. Note: headless Chromium uses software rendering, so treat `max_frame_gap_ms` as a coarse jank indicator (flag huge spikes > 250ms), not a replacement for final GPU smoothness checks.
- **Runtime cleanliness:** `console_errors: []` and `failed_requests: []`.

### 4. Fix Root Causes & Re-Verify
- Fix stuck `.reveal` bugs with safe thresholds (`threshold: 0.05`–`0.1`), immediate above-the-fold visibility, and a reduced-motion fallback (`opacity: 1; transform: none`).
- Fix lagging or offset custom cursors (`transform: translate3d(...)`, `pointer-events: none`, fixed positioning in viewport coords, clean `mousemove` listener cleanup).
- Re-run `nazar motion` after edits and compare before/after `filmstrip.png` + metrics.

### 5. Be Honest About What Cannot Be Proven Headlessly
Always report: functional correctness (triggers, opacity/transform deltas, cursor tracking, zero stuck-hidden sections, zero runtime errors) is verified via `filmstrip.png` + `motion.json`, while exact 60fps GPU easing "feel" deserves a quick human glance in `--visible` or `nazar live`.
