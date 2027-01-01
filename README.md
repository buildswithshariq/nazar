# nazar

**Visual "eyes" for coding agents working on websites** — built in [Blood](https://github.com/anomalyco/blood) (`toolchain: "0.0.27"`).

`nazar` lets your coding agent (`agy` CLI or any MCP-capable agent) actually **see** a webpage at desktop (`1440px`) and mobile (`390px`), catch broken UI and runtime bugs automatically, scan design tokens politely, compare before/after edits pixel by pixel, and loop with you via click-to-comment feedback on `localhost`.

---

## The Problem

Coding agents can write HTML, CSS, and React quickly — **but they are blind**:

1. **They guess how a page looks.** Code compiles cleanly even when a card overflows on mobile, a button falls below the fold, or a loading spinner gets stuck on screen.
2. **They miss runtime errors.** Uncaught exceptions, silent `401`/`500` API calls, and crashed third-party `<iframe>` embeds don't show up in `tsc` or `vite build`.
3. **Feedback loops are slow and vague.** Describing UI tweaks in text (*"move that third button slightly left"*) forces extra back-and-forth, and agents can't verify whether a CSS edit visually changed anything.
4. **Existing browser setups are heavy.** Installing full automation stacks just to grab two screenshots, check overflow, and diff two PNGs adds friction and brittle dependencies.

## The Solution: `nazar`

One fast native binary (`~2.6 MB`) that speaks the Chrome DevTools Protocol directly and exposes both a **JSON-first CLI** and a **9-tool stdio MCP server**:

| Problem | How `nazar` solves it |
|---|---|
| Blind to desktop & mobile layout | Captures `1440×900` & `390×844` PNGs (plus optional `768`/`1280`/custom widths) and returns inline MCP images straight to the agent |
| Hidden mobile overflow | Measures against the **intended viewport width** (`390` / `1440`), catching Chrome's mobile zoom-out trick where `innerWidth` silently widens |
| Runtime & iframe errors | Captures `console.error`, uncaught exceptions, failed requests, and HTTP `>= 400` responses with **source frame / iframe attribution** |
| Slow SPAs showing spinners | Smart wait flags (`--wait-idle`, `--wait-for SEL`, `--wait-text-gone TXT`, `--wait-ms MS`) let client-side apps finish rendering before capture |
| Unchecked UX / a11y gaps | Runs `QualityAudit`: missing `alt`, broken images, clipped text, unlabeled inputs, empty controls, heading skips, WCAG AA contrast **with exact `low_contrast_items` selectors**, `< 44×44px` mobile tap targets **with exact `small_tap_target_items` selectors**, family-grouped unloaded fonts (no Google Fonts subset noise), below-the-fold CTAs, WebGL availability, and CLS/LCP |
| Scroll-reveal & custom-cursor motion | `nazar motion` drives real CDP `mouseWheel` & `mouseMoved` events, stitches a pure-Blood **`filmstrip.png`** storyboard, tracks selector `x`/`y`/`opacity`/`transform` deltas, counts active animations + rAF frame gaps, and flags stuck `opacity: 0` `.reveal` sections |
| Vague UI change requests | **Live mode** (`localhost` only) adds a click-to-comment overlay saving selector, bounding box, viewport, element crop PNG, and comment as JSON |
| "Did my CSS edit actually work?" | `nazar reload` & `nazar diff` compare before/after PNGs pixel by pixel using Blood's pure `image.diff`, returning `% changed` and a highlighted diff PNG |
| Starting a new UI from a reference | **Scan mode** politely crawls same-domain pages (respects `robots.txt`, rate-limits, never logs in or submits forms) and writes `design.md` + `design.json` with normalized `#hex`/`rgba` colors — **design tokens only, no logos, photos, or body text** |

---

## Real Issues `nazar` Catches Out of the Box

Examples from real scans:
- **Unauthenticated `401` bursts on first paint:** Caught 4 logged-in API requests firing while a user was still on the signup screen.
- **Broken embedded `<iframe>` previews:** Connected an uncaught `THREE.WebGLRenderer` crash straight to the exact card showing *"This page couldn't load"* in the screenshot.
- **Mobile fold cut-offs:** Flagged `"below_fold_ctas": ["Sign in here"]` on `390×844` automatically — no squinting required.
- **Touch target & contrast gaps:** Flagged `99` mobile buttons/chips under `44×44px` and low-contrast input text in one pass.
- **Mobile zoom-out overflow:** Detected a `600px` element on a `390px` viewport even after Chrome widened `window.innerWidth` to `600`.

---

## One-Prompt Agent Setup

Paste this into your coding agent (`agy`, Claude Code, OpenCode, Cursor, etc.) and let it set up everything for you:

````text
Set up `nazar` from https://github.com/buildswithshariq/nazar:
1. Clone the repo into a permanent folder (e.g. `~/tools/nazar`) if not already cloned.
2. Check prerequisites: Blood `0.0.27` (install from https://github.com/anomalyco/blood if missing), Clang 16+, and Chrome/Chromium (or Playwright's Chromium cache).
3. Inside the repo, run `blood check && blood test && blood build -o ./nazar`.
4. Register the built binary as a stdio MCP server named `nazar` with arg `mcp`:
   - For `agy` CLI: run `agy mcp add nazar <ABSOLUTE_PATH_TO_nazar> mcp` and verify with `agy mcp list`.
   - For other MCP clients: add `{"mcpServers":{"nazar":{"command":"<ABSOLUTE_PATH_TO_nazar>","args":["mcp"]}}}` to the MCP config.
5. Install the 7 bundled skills from `<REPO_DIR>/skills/` into your agent's global skills location so they stay active across all projects:
   - For `agy` CLI: add `{"entries":[{"path":"<REPO_DIR>/skills"}]}` to `~/.gemini/config/skills.json` (merging with any existing entries), or copy the folders into `~/.gemini/config/skills/`.
   - For Claude Code / Cursor / OpenCode: copy `<REPO_DIR>/skills/nazar-*` into `~/.claude/skills/`, `~/.cursor/skills/`, or your agent's skills directory.
6. Whenever you use `nazar` (or do website QA, scroll/cursor animation audits, UI recreation, teardown, component polish, live review, or auth flow audits), ALWAYS read and follow the matching `nazar-*` skill automatically without waiting for me to mention it:
   - `nazar-responsive-qa`: zero-overflow `390,768,1280,1440` + light/dark QA using `low_contrast_items` / `small_tap_target_items` selectors and `diff` verification.
   - `nazar-motion-qa`: scroll-reveal, parallax, GSAP/Lenis wheel scroll, and custom-cursor / magnetic-hover sweeps (`nazar motion --mode scroll|mouse|both --track CSS`) with `filmstrip.png` & `motion.json`.
   - `nazar-ui-clone`: design-token scan + visual & motion recreation (original assets/copy only).
   - `nazar-site-teardown`: 6-part visual, token, responsive, a11y, motion, and runtime teardown.
   - `nazar-component-polish`: surgical below-fold-safe `--selector` crops, computed styles, `move`/`wheel`/`click` actions, and `--allow-resize` pixel diffs.
   - `nazar-live-review`: localhost click-to-comment loop (`live` -> `feedback` -> `reload` -> `decide`).
   - `nazar-auth-flow-check`: authenticated dashboards with `--header`, `--cookie`, and `--storage-state` (never leak secrets).
7. Use all 9 `nazar_*` MCP tools seamlessly: `nazar_capture` (size-guarded `include_images`, dark mode, `--selector` crop, `actions_json` with `click`/`type`/`hover`/`move`/`wheel`/`scroll`/`wait`), `nazar_check`, `nazar_scan`, `nazar_diff` (`allow_resize` optional), `nazar_motion`, and `nazar_live_*` (`status`, `feedback`, `reload`, `decide`).
8. Verify the binary works by running `<ABSOLUTE_PATH_TO_nazar> help` and a quick check on a simple `data:text/html` URL with `--json`.
9. Tell me the installed path, confirm all 7 skills are registered, and remind me to restart the agent session so the 9 `nazar_*` MCP tools and skills load.
````

---

## Requirements & Build

- [Blood](https://github.com/anomalyco/blood) (`v0.0.27`, pinned in `package.blood`)
- Clang 16+
- Chrome / Chromium (automatically finds Playwright's `chrome-headless-shell` for headless runs, full `chrome` for `--visible`, or pass `--chrome PATH` / `NAZAR_CHROME`)

```sh
blood check
blood test
blood build -o ./nazar
```

---

## Quick Start & Usage

### 1. Capture + Audit a Page (`capture` / `check`)

Take desktop (`1440×900`) and mobile (`390×844`) screenshots plus full console, network, overflow, and quality checks:

```sh
# Basic capture with JSON output for agents
nazar capture https://example.com -o .nazar/capture --json

# SPA with smart settling, dark/light mode, reduced motion, component crop, extra breakpoints, and actions
nazar capture http://localhost:3000 \
  --wait-idle \
  --wait-text-gone "Loading..." \
  --color-scheme both \
  --reduced-motion \
  --selector "#hero-cta" \
  --viewports 390,768,1280,1440 \
  --actions '[{"kind":"click","selector":"#menuBtn"}]' \
  --fail-on-issues \
  --json

# Inspect an authenticated dashboard without replaying login steps
nazar capture http://localhost:3000/dashboard \
  --header "Authorization: Bearer $TOKEN" \
  --cookie "session=$SID" \
  --storage-state ./auth-state.json \
  --json

# Checks only (no screenshots saved)
nazar check http://localhost:3000 --wait-idle --ignore-401 --json
```

If any visible element sticks off-screen on mobile, `nazar capture` also writes `mobile-annotated.png` with amber highlight boxes around the offending elements.

**Exit codes:** `0` ok · `1` error · `2` issues found (when `--fail-on-issues` is set — handy for CI gates!).

**Sample `nazar check --json` output:**
```json
{
  "url": "https://example.com/",
  "console_errors": [],
  "failed_requests": [],
  "desktop": { "viewport": "desktop", "inner_width": 1440, "scroll_width": 1440, "has_horizontal_overflow": false, "overflow_px": 0, "offscreen": [] },
  "mobile":  { "viewport": "mobile",  "inner_width": 390,  "scroll_width": 390,  "has_horizontal_overflow": false, "overflow_px": 0, "offscreen": [] },
  "extra_viewports": [{ "viewport": "768px", "inner_width": 768, "scroll_width": 768, "has_horizontal_overflow": false, "overflow_px": 0, "offscreen": [] }],
  "audit": {
    "has_viewport_meta": true,
    "webgl_available": false,
    "missing_alt_images": 0,
    "broken_images": 0,
    "unlabeled_inputs": 0,
    "empty_buttons_links": 0,
    "heading_skips": 0,
    "low_contrast_count": 1,
    "clipped_text_count": 0,
    "small_tap_targets": 2,
    "cls": 0.0,
    "dom_content_loaded_ms": 142,
    "lcp_ms": 380,
    "unloaded_fonts": [],
    "below_fold_ctas": ["Sign in here"]
  }
}
```

Optional `.nazarignore` in your project root lets you silence intentional noise:
```text
# Ignore expected auth probes before login
ignore-401
# Ignore noisy third-party hosts
domain:analytics.example.com
```

---

### 2. Design Reference Scan (`scan`)

Politely crawl same-domain pages to produce screenshots, `design.json`, and `design.md`:

```sh
nazar scan https://example.com --max-pages 10 --delay-ms 500 --wait-idle -o .nazar/scan
```

Safety & politeness guarantees:
- Canonicalizes URLs (drops `#fragments`, default `:80`/`:443`, and trailing-slash root duplicates).
- Fetches and respects `robots.txt` (`Allow`, `Disallow`, `Crawl-delay`, plus `User-agent: nazar`).
- Rate-limits every page load (`max(--delay-ms, Crawl-delay)`).
- Never logs in, never submits forms, and skips auth/logout paths and non-HTML assets.
- Normalizes CSS colors (including `oklab`/`lab`) to clean `#rrggbb` / `rgba(...)`.
- Extracts **design tokens only** (sections, colors, fonts, spacing, layout) — never logos, photos, or body text.

---

### 3. Localhost Click-to-Comment Loop (`live` → `feedback` → `reload` → `decide`)

Strict **localhost-only** mode (`localhost`, `127.0.0.1`, `[::1]`; refuses external hosts and userinfo-spoofed URLs):

```sh
# 1. Open your local app with the floating nazar overlay (Pick / 1440 / 390 / Notes)
#    Optional: --watch auto-reloads on file changes, --split writes a side-by-side HTML viewer
nazar live http://localhost:3000 -o .nazar/live --watch ./src --split

# 2. Click "Pick" in the browser, click any element, type the change you want, hit Save.
#    nazar saves selector, bounding box, viewport, before PNG, element crop PNG, and comment.

# 3. Your coding agent reads the feedback JSON and edits your source code:
nazar status -o .nazar/live --json
nazar feedback -o .nazar/live --json

# 4. Reload and capture fresh after-screenshots + pixel diff PNGs:
nazar reload -o .nazar/live --json

# 5. Approve or reject each change (from CLI, MCP, or the in-page Notes drawer):
nazar decide fb-1 --approve --note "Spacing looks sharp" -o .nazar/live
```

---

### 4. Compare Any Two Screenshots (`diff`)

```sh
nazar diff before.png after.png -o diff.png --tolerance 2 --json

# Tolerate minor height/width changes by padding to max(w) x max(h)
nazar diff before.png after.png -o diff.png --allow-resize --json
```

Outputs `mismatched_pixels`, `total_pixels`, `changed_percent`, `max_delta`, `dirty` bounding box, optional `size_mismatch`/`before_size`/`after_size` metadata, and writes a magenta-highlighted diff PNG showing exactly what changed.

---

### 5. Scroll, Animation & Custom-Cursor Audit (`motion`)

Test scroll-triggered reveals (`.reveal`, AOS, GSAP ScrollTrigger, Lenis) and `mousemove`-driven custom cursors using **real CDP `mouseWheel` and `mouseMoved` events** — zero `ffmpeg` required:

```sh
# Scroll-reveal & parallax storyboard
nazar motion http://localhost:3000 --mode scroll --frames 6 --track ".reveal" -o .nazar/motion --json

# Custom-cursor tracking sweep
nazar motion http://localhost:3000 --mode mouse --frames 5 \
  --from-x 180 --from-y 220 --to-x 1120 --to-y 620 \
  --track ".custom-cursor" -o .nazar/motion-cursor --json

# Both scroll + cursor in one command
nazar motion http://localhost:3000 --mode both --frames 8 -o .nazar/motion-both --json
```

Writes individual `frame-0N.png` files, a single dark-framed **`filmstrip.png`** storyboard, and `motion.json` with `max_frame_diff_pct`, `total_scroll_diff_pct`, `tracked_moved_px`, `tracked_opacity_changed`, `tracked_transform_changed`, `stuck_hidden_count`/`stuck_hidden_selectors`, `active_animations_peak`, `max_frame_gap_ms`, and `estimated_fps`.

---

## Using with `agy` CLI (MCP)

Register the binary once:

```sh
agy mcp add nazar /path/to/nazar mcp
agy mcp list
```

Restart `agy` to load all **9** MCP tools:

| Tool | Purpose |
|---|---|
| `nazar_capture` | Desktop/mobile/dark screenshots, below-fold-safe `--selector` crop, annotated mobile PNG, full audit, and size-guarded `include_images: true` (auto JPEG/resize fallback so stdio frames never overflow) |
| `nazar_check` | Console/exception (`line` 1-indexed), network (`source_frame`), overflow, multi-viewport, a11y, `low_contrast_items` & `small_tap_target_items` selectors, broken images, clipped text, family-grouped fonts, fold CTAs, CLS/LCP, and WebGL audit |
| `nazar_scan` | Polite same-domain scan writing `design.md`, `design.json`, and screenshots |
| `nazar_diff` | Pixel-by-pixel diff between two PNGs (optional `allow_resize: true` padded mode) |
| `nazar_motion` | Real CDP `mouseWheel` / `mouseMoved` sweep producing stitched `filmstrip.png` + `motion.json` |
| `nazar_live_status` | Live session feedback counts & reload state |
| `nazar_live_feedback` | Read saved click-to-comment JSON (`before`, `after`, `crop`, `diff`, `diff_percent`, comment, status) |
| `nazar_live_reload` | Re-capture after-screenshots, visual diff PNGs, and updated issue counts for pending feedback |
| `nazar_live_decide` | Mark a feedback item `approved` or `rejected` |

Other flags available on `capture`, `check`, and `scan`: `--color-scheme light|dark|both`, `--reduced-motion`, `--header "Key: Value"`, `--cookie "name=value"`, `--storage-state FILE`, `--selector CSS` (`capture` / `nazar_capture`), `--enable-webgl` (SwiftShader software WebGL for 3D/Three.js sites), `--full-page`, `--visible`, `--chrome PATH`, `--ignore-401`, `--ignore-domain HOST`.

Pre-built release archives (`linux-x86_64`, `linux-arm64`, `macos-arm64` + `SHA256SUMS.txt`) are built automatically on version tags (`v*`) via [`.github/workflows/release.yml`](.github/workflows/release.yml).

---

## Agent Skills (`skills/`)

`nazar` ships 7 ready-to-use agent skills — see [`skills/README.md`](skills/README.md):

| Skill | When to use |
|---|---|
| [`nazar-responsive-qa`](skills/nazar-responsive-qa/SKILL.md) | Zero-overflow Desktop, Tablet, Mobile, and Dark-Mode QA gate with exact offender selectors & pixel-diff verification |
| [`nazar-motion-qa`](skills/nazar-motion-qa/SKILL.md) | Scroll-reveal, parallax, GSAP/Lenis wheel scroll, custom-cursor tracking, and stuck `opacity: 0` reveal audits |
| [`nazar-ui-clone`](skills/nazar-ui-clone/SKILL.md) | Recreate a reference site's layout, palette, typography, spacing, and motion faithfully (with original assets/copy) |
| [`nazar-site-teardown`](skills/nazar-site-teardown/SKILL.md) | Structured visual, UX, design-system, motion, accessibility, and runtime teardown |
| [`nazar-component-polish`](skills/nazar-component-polish/SKILL.md) | Surgical single-component CSS iteration with below-fold-safe `--selector` crops, computed styles, and pixel diffs |
| [`nazar-live-review`](skills/nazar-live-review/SKILL.md) | Human-in-the-loop localhost click-to-comment loop (`live` → `feedback` → `reload` → `decide`) |
| [`nazar-auth-flow-check`](skills/nazar-auth-flow-check/SKILL.md) | Authenticated dashboards, SPAs, modals, and interactive states without leaking secrets |

Register them once in `agy` via `~/.gemini/config/skills.json`:

```json
{
  "entries": [
    { "path": "/path/to/nazar/skills" }
  ]
}
```

---

## Why Blood?

- **Explicit capabilities & no unaudited TLS:** `package.blood` pins `toolchain: "0.0.27"` and declares minimal grants; CDP connects to loopback `ws://127.0.0.1` using `http.WsConn` with `tls.Disabled`.
- **Zero-FFI image processing:** Cropping, off-screen box annotations, and pixel diffs use Blood's pure `image` package.
- **Native MCP & CLI:** Built directly on Blood's `mcp` and `mcp.stdio` packages — single static-friendly binary, fast startup, no Node/Python runtime required.

---

## Project Layout (in simple words)

- `package.blood` / `package.lock` — Blood manifest and locked deps (`http`, `tls`, `mcp`, `mcp.stdio`, `image`).
- `error.blood` — Shared error enum and readable formatter.
- `chrome.blood` — Locates/launches Chromium (prefers Playwright `chrome-headless-shell` when headless, supports `--enable-webgl`) and cleans up temp profiles.
- `cdp.blood` — Minimal CDP WebSocket client, smart waits, real `mouseMoved`/`mouseWheel` dispatch, and `UiAction` runner (`click`, `type`, `scroll`, `hover`, `move`, `wheel`, `wait`).
- `checks.blood` — Console/network/iframe attribution, `.nazarignore`, overflow/off-screen, multi-viewport sweep, and `QualityAudit` (with `low_contrast_items`, `small_tap_target_items`, and family-grouped `unloaded_fonts`).
- `img_ops.blood` — Pure-Blood PNG crop (bounds-guarded), amber issue-box annotations, `image.diff` (strict & opt-in padded `--allow-resize`), and `filmstrip.png` storyboard stitcher.
- `capture.blood` — Single-session desktop/mobile/dark capture, below-fold-safe CDP-clipped `--selector` crop, annotated mobile PNG, and checks/audit.
- `motion.blood` — Scroll-reveal & custom-cursor sweep engine (`nazar motion`) producing `filmstrip.png`, `frame-0N.png`, and `motion.json`.
- `overlay.blood` — Shadow DOM click-to-comment overlay (`Pick`, `1440`/`390` toggle, `Notes` drawer with `Approve`/`Reject`).
- `live.blood` — Strict localhost-only live mode, element crop & diff on reload, `split.html` viewer, pure-Blood `--watch` polling, and `live_status`.
- `robots.blood` — Pure `robots.txt` parser/matcher, URL canonicalizer, and same-origin filter.
- `design.blood` — Design-token extractor (`#hex`/`rgba` color normalization, layout-band fallback, full errors) and `design.md` renderer.
- `scan.blood` — Polite same-domain crawler.
- `mcp_server.blood` — Stdio MCP server (9 tools, size-guarded inline images with auto JPEG/resize fallback).
- `main.blood` — Unified CLI dispatcher.
- `skills/` — 7 agent runbook skills (`SKILL.md`) for QA, motion/cursor audits, UI recreation, teardown, component polish, live review, and auth audits.
- `*_tests.blood` — 45 unit and real-Chromium end-to-end tests.
