---
name: nazar-responsive-qa
description: Run a strict zero-overflow Desktop, Tablet, Mobile, and Dark-Mode visual QA pass on any web page using nazar, inspect annotated overflow screenshots, fix every layout/runtime/a11y bug, and verify fixes with pixel diffs.
---

# Nazar Responsive & Dark-Mode QA Gate

Use this skill after building or modifying any webpage, component, or CSS layout — before telling the user the work is done.

## Core Rule
Never assume a page looks right because `tsc`, `vite build`, or `next build` passed. Always verify the rendered page across desktop, tablet, mobile, and dark mode with `nazar`.

## Step-by-Step Workflow

### 1. Capture Multi-Viewport + Light & Dark Mode
Run `nazar` via MCP (`nazar_capture` with `include_images: true`) or CLI:

```sh
nazar capture <URL>   --viewports 390,768,1280,1440   --color-scheme both   --wait-idle   --fail-on-issues   --json   -o .nazar/qa-before
```

- For SPAs with loading states, add `--wait-for "<MAIN_SELECTOR>"` or `--wait-text-gone "Loading"`.
- If the app fires expected pre-login auth probes, add `--ignore-401` (or configure `.nazarignore`).

### 2. Inspect Both JSON Metrics and Screenshots
Check every field in the JSON report against these pass thresholds:

- **Zero horizontal overflow:** `desktop.has_horizontal_overflow == false`, `mobile.has_horizontal_overflow == false`, and every entry in `extra_viewports` has `overflow_px <= 0`.
- **Zero runtime / network failures:** `console_errors: []` and `failed_requests: []`. Use `console_errors[].line` and `source_frame` to jump straight to the failing file/iframe.
- **Zero broken or clipped UI:** `broken_images == 0`, `clipped_text_count == 0`, `missing_alt_images == 0`, `unlabeled_inputs == 0`, `empty_buttons_links == 0`, `heading_skips == 0`.
- **Light AND Dark contrast:** `audit.low_contrast_count == 0` AND `dark_audit.low_contrast_count == 0`. Jump straight to offenders using `low_contrast_items[]` (`selector`, `ratio`, `threshold`, `color`, `background`).
- **Mobile ergonomics:** `small_tap_targets == 0` (every button/link >= `44x44px` — use `small_tap_target_items[]` for exact selectors and dimensions) and primary CTA not listed in `below_fold_ctas`.
- **Fonts & layout stability:** `unloaded_fonts` (grouped per family so unused `unicode-range` subsets do not false-flag) should contain zero broken/missing fonts, and `cls < 0.1` (add explicit `width`/`height` or `aspect-ratio` to images/media if CLS > 0).
- **Animated/scroll-reveal pages:** Also run `nazar-motion-qa` (`nazar motion --mode both`) so `.reveal` sections stuck at `opacity: 0` or broken custom cursors are caught.

Always visually inspect `desktop.png`, `mobile.png`, `desktop-dark.png`, `mobile-dark.png`, and (if present) `mobile-annotated.png`.

### 3. Fix Root Causes (Not Band-Aids)
- Prefer fixing overflowing containers (`max-w-full`, `min-w-0` on flex/grid children, `overflow-wrap: break-word`, responsive grids) over slapping `overflow-x: hidden` on `body` (which hides clipped content).
- Fix dark-mode contrast using semantic theme tokens rather than hardcoded hex colors.
- Ensure every form input has a real `<label for="...">` or `aria-label` (not just `placeholder`).

### 4. Re-Capture & Prove the Fix with `nazar diff`
```sh
nazar capture <URL>   --viewports 390,768,1280,1440   --color-scheme both   --wait-idle   --fail-on-issues   --json   -o .nazar/qa-after

nazar diff .nazar/qa-before/mobile.png .nazar/qa-after/mobile.png   -o .nazar/qa-diff-mobile.png --json
```

- If a CSS fix slightly changed total page height (e.g., wrapped text or fixed spacing), add `--allow-resize` (MCP `allow_resize: true`) to get a padded diff instead of a size-mismatch error.

Confirm exit code `0` and verify `changed_percent > 0` inside the expected `dirty` bounding box.

### 5. Report Concisely
Summarize: breakpoints checked, issues found and fixed (with exact selectors/line numbers), before/after pixel diff `%`, and final pass status.
