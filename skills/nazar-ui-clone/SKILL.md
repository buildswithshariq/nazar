---
name: nazar-ui-clone
description: Study a reference website's exact layout structure, color palette, typography, spacing, and responsive behavior using nazar scan and capture, then recreate the interface faithfully with clean code and verify visual parity step by step.
---

# Nazar Pixel-Faithful UI Recreation

Use this skill when the user shares a reference URL and asks to recreate its interface, layout system, or visual polish with high fidelity.

## Important Boundary
Use `nazar scan` to extract **design tokens and structural layout** (palette, typography scale, spacing rhythm, section geometry). Never copy copyrighted logos, photography, or proprietary copy verbatim unless the user owns the site — substitute clean original text, icons, and assets.

## Step-by-Step Workflow

### 1. Scan Design Tokens & Capture Reference Views
```sh
nazar scan <REFERENCE_URL> --max-pages 3 --delay-ms 500 --wait-idle -o .nazar/ref-scan --json
nazar capture <REFERENCE_URL> --full-page --color-scheme both --wait-idle -o .nazar/ref-capture --json
```

Read `.nazar/ref-scan/design.md` and `.nazar/ref-scan/design.json`, and visually inspect `.nazar/ref-capture/desktop.png` and `mobile.png` (plus dark variants if the site supports dark mode).

### 2. Write a Structured Visual Spec Before Coding
Before writing a single line of HTML/CSS/React, document:
1. **Page Anatomy (Top to Bottom):** Every section (`header`, `hero`, `feature grid`, `social proof`, `pricing`, `footer`), its column count on `1440px` vs `390px`, max container width, and vertical padding rhythm.
2. **Color System:** Exact normalized `#hex` / `rgba` tokens from `design.json` mapped to semantic variables (`--bg-canvas`, `--bg-surface`, `--text-primary`, `--text-muted`, `--border`, `--accent`).
3. **Typography Scale:** Exact font families, sizes, weights, and line heights for display headings, section titles, body copy, captions, and buttons.
4. **Component Details:** Border radii, shadow depth, border thickness, button heights, card padding, hover/focus transitions, and responsive collapse rules.

### 3. Build Token-First
- Define all extracted colors, font sizes, radii, and spacing variables in `:root` / `tailwind.config` first.
- Build section by section matching the exact container `max-width`, grid ratios, and typography hierarchy.

### 4. Visual Parity Loop (Desktop, Mobile & Component Crops)
Capture your local implementation:
```sh
nazar capture <LOCAL_URL> --full-page --color-scheme both --wait-idle -o .nazar/build-v1 --json
```

Compare your screenshots side by side against `.nazar/ref-capture/desktop.png` and `mobile.png`. For high-detail sections (navbar, hero, pricing card), use `--selector`:
```sh
nazar capture <LOCAL_URL> --selector "#hero" -o .nazar/hero-check --json
```

Inspect `element.png` and `element_styles` (`padding`, `gap`, `font_size`, `color`, `background_color`) and tune spacing, type scale, and alignment until visual proportions match on both `1440px` and `390px`.

### 5. Final Verification (Layout + Motion)
Run:
```sh
nazar check <LOCAL_URL> --viewports 390,768,1280,1440 --color-scheme both --fail-on-issues --json
```
Confirm zero overflow, zero broken images, zero contrast errors (fixing exact selectors from `low_contrast_items`), and clean mobile tap targets (from `small_tap_target_items`). If the page includes scroll-reveal, parallax, or a custom cursor, also run `nazar-motion-qa`:
```sh
nazar motion <LOCAL_URL> --mode both --frames 6 -o .nazar/build-motion --json
```
Verify `stuck_hidden_count == 0` and visually inspect `filmstrip.png`.
