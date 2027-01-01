---
name: nazar-site-teardown
description: Perform a comprehensive visual, UX, design-system, accessibility, performance, and runtime engineering teardown of any website using nazar scan, capture, and check.
---

# Nazar Deep Website Teardown

Use this skill when the user asks for a detailed description, audit, UX critique, or technical breakdown of a website.

## Step-by-Step Workflow

### 1. Gather Full Visual, Token & Diagnostic Evidence
Run `scan` and `capture` on the target URL:
```sh
nazar scan <URL> --max-pages 5 --delay-ms 500 --wait-idle -o .nazar/teardown-scan --json
nazar capture <URL> --full-page --viewports 390,768,1280,1440 --color-scheme both --wait-idle -o .nazar/teardown-capture --json
nazar motion <URL> --mode both --frames 6 --wait-idle -o .nazar/teardown-motion --json
```

Inspect:
- `.nazar/teardown-scan/design.md` & `design.json`
- `.nazar/teardown-capture/desktop.png`, `mobile.png`, `desktop-dark.png`, `mobile-dark.png`, and `mobile-annotated.png` (if generated)
- The full JSON output from `capture` (console errors, network failures, overflow, `audit`, `dark_audit`).

### 2. Deliver a Structured 6-Part Teardown
Base every claim strictly on observed screenshots and JSON output:

1. **Overview & Visual Hierarchy:** What the page communicates above the fold (`1440x900` & `390x844`), section-by-section flow, and CTA placement (noting any `below_fold_ctas`).
2. **Design System & Tokens:** Primary/surface/accent `#hex` palette, typography scale (families, sizes, weights, line heights), container `max_container_width`, grid/flex usage, and spacing scale.
3. **Responsive & Dark-Mode Behavior:** Exact overflow findings across `390px`, `768px`, `1280px`, `1440px` (with offending CSS selectors), plus whether dark mode works cleanly or introduces `dark_audit.low_contrast_count` regressions.
4. **Accessibility & Ergonomics:** Exact counts and offending CSS selectors from `low_contrast_items` and `small_tap_target_items`, plus `missing_alt_images`, `broken_images`, `unlabeled_inputs`, `empty_buttons_links`, `heading_skips`, `clipped_text_count`, and family-grouped `unloaded_fonts`.
5. **Motion, Runtime, Network & Performance Health:** `filmstrip.png` & `motion.json` (`max_frame_diff_pct`, `stuck_hidden_selectors`, `active_animations_peak`, `max_frame_gap_ms`), `console_errors` (with 1-indexed line numbers & iframe attribution), `failed_requests` (HTTP 4xx/5xx or blocked assets), `cls`, `dom_content_loaded_ms`, and `lcp_ms`.
6. **Prioritized Action Plan:** Top 3–5 highest-impact fixes ordered by severity (P0 broken layout/runtime -> P1 contrast/a11y/mobile -> P2 polish/perf).
