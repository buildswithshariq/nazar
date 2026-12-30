# nazar

Visual "eyes" for coding agents working on websites, written in [Blood](https://github.com/anomalyco/blood) (`toolchain: "0.0.27"`).

Controls headless or visible Chromium over CDP using Blood's `http.WsConn` (`tls.Disabled`, zero unaudited TLS), uses Blood's pure `image` package for element crops, issue annotations, and pixel diff PNGs, and exposes both a JSON-first CLI and a stdio MCP server for `agy` CLI.

## Commands

```sh
# Capture desktop (1440x900) + mobile (390x844) PNGs, annotated mobile PNG (if offscreen issues exist),
# plus console/network/iframe/overflow/a11y/contrast/font/fold/WebGL audit
nazar capture <url> [-o .nazar/capture] [--wait-ms 500] [--wait-idle] [--wait-for SEL] [--wait-text-gone TXT] \
  [--actions JSON] [--viewports 390,768,1280,1440] [--enable-webgl] [--ignore-401] [--ignore-domain HOST]... \
  [--visible] [--full-page] [--fail-on-issues] [--json]

# Run checks & quality audit without saving screenshots
nazar check <url> [--wait-ms 500] [--wait-idle] [--wait-for SEL] [--wait-text-gone TXT] \
  [--actions JSON] [--viewports 390,768,1280,1440] [--enable-webgl] [--ignore-401] [--ignore-domain HOST]... \
  [--fail-on-issues] [--json]

# Polite same-domain scan (URL canonicalization, robots.txt, rate limit, normalized #hex/rgba colors, full errors)
nazar scan <url> [--max-pages 20] [--delay-ms 500] [--wait-ms 500] [--wait-idle] \
  [--enable-webgl] [--ignore-401] [-o .nazar/scan] [--full-page] [--json]

# Pixel-by-pixel visual diff using Blood's `image.diff`
nazar diff <before.png> <after.png> [-o diff.png] [--tolerance 2] [--json]

# Localhost-only live mode (click-to-comment overlay, element crop, visual diff on reload, --watch, --split)
nazar live http://localhost:3000 [-o .nazar/live] [--watch ./src] [--split] [--enable-webgl] [--headless]
nazar status   [-o .nazar/live] [--json]
nazar feedback [-o .nazar/live] [--json]
nazar reload   [-o .nazar/live] [--signal] [--json]
nazar decide   <id> --approve|--reject [--note TEXT] [-o .nazar/live] [--json]

# Stdio MCP server for agy or any MCP-capable coding agent
nazar mcp
```

Optional `.nazarignore` in the current directory supports `ignore-401` and `domain:<host>` lines.

## Build

Requires [Blood](https://github.com/anomalyco/blood) (`v0.0.27`), Clang 16+, and Chrome/Chromium (or Playwright's Chromium cache).

```sh
blood check
blood test
blood build -o ./nazar
```

## Using with `agy` CLI (MCP)

```sh
agy mcp add nazar /path/to/nazar mcp
agy mcp list
```

Tools exposed (`8`):
- `nazar_capture` — screenshots + full checks/audit + optional `include_images: true` inline PNG blocks
- `nazar_check` — console/exception/network (with `source_frame`), overflow, multi-viewport, a11y, contrast, font, tap-target, fold, and WebGL audit
- `nazar_scan` — polite same-domain scan with normalized URLs, `#hex`/`rgba` colors, and full error lists
- `nazar_diff` — pixel diff PNG + `changed_percent` + dirty bounding box
- `nazar_live_status` — summary counts of live feedback state
- `nazar_live_feedback` — read feedback items (`before`, `after`, `crop`, `diff`, `diff_percent`, comment, status)
- `nazar_live_reload` — capture fresh after-screenshots, diff PNGs, and updated issue counts
- `nazar_live_decide` — mark a feedback item `approved` or `rejected`

## Files

- `package.blood` — Blood manifest pinning `toolchain: "0.0.27"` and deps (`http`, `tls`, `mcp`, `mcp.stdio`, `image`).
- `error.blood` — Shared error enum and formatter.
- `chrome.blood` — Finds/launches Chromium (prefers Playwright `chrome-headless-shell` when headless, supports `--enable-webgl` SwiftShader).
- `cdp.blood` — CDP WebSocket client + smart waits (`wait_for_network_idle`, `wait_for_selector`, `wait_for_text_gone`) + `UiAction` runner (`click`, `type`, `scroll`, `hover`, `wait`).
- `checks.blood` — Console/network/iframe attribution, `.nazarignore`, overflow/off-screen, multi-viewport sweep, and `QualityAudit` (a11y, WCAG contrast, tap targets, fonts, fold CTAs, WebGL).
- `img_ops.blood` — Pure-Blood PNG crop, amber off-screen box annotations, and `image.diff` visual diff PNG generator.
- `capture.blood` — Single-session desktop/mobile capture + annotated mobile PNG + full checks/audit.
- `overlay.blood` — Shadow DOM click-to-comment overlay (`Pick`, `1440`/`390` toggle, `Notes` drawer with `Approve`/`Reject`).
- `live.blood` — Strict localhost-only live mode, element crop & diff on reload, `split.html` side-by-side viewer, pure-Blood `--watch` polling, and `live_status`.
- `robots.blood` — Pure `robots.txt` parser/matcher, URL canonicalizer, and same-origin filter.
- `design.blood` — Design-token extractor (`#hex`/`rgba` color normalization via canvas, layout-band fallback, full errors) and `design.md` renderer.
- `scan.blood` — Polite same-domain crawler.
- `mcp_server.blood` — Stdio MCP server (8 tools, inline PNG support).
- `main.blood` — Unified CLI dispatcher (`--fail-on-issues`, `diff`, `status`, etc.).
- `*_tests.blood` — 30 unit and real-Chromium end-to-end tests.
