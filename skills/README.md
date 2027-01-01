# nazar Agent Skills Pack

Drop this `skills/` directory into the root of `buildswithshariq/nazar`, register it in `agy` via `~/.gemini/config/skills.json` (`{"entries":[{"path":"/path/to/nazar/skills"}]}`), or copy any skill folder into your coding agent's skills directory (e.g. `~/.gemini/config/skills/`, `.claude/skills/`, or `.cursor/skills/`).

## Included Skills (7)

| Skill | Purpose | Primary `nazar` Commands / MCP Tools |
|---|---|---|
| `nazar-responsive-qa` | Zero-overflow Desktop + Tablet + Mobile + Dark-Mode QA gate with exact offender selectors and pixel-diff verification | `nazar_capture`, `nazar_check`, `nazar_diff` |
| `nazar-motion-qa` | Scroll-reveal, parallax, GSAP/Lenis wheel scroll, custom-cursor tracking, active animations, rAF gaps, and stuck `opacity: 0` reveal audits | `nazar_motion`, `nazar_capture` (`move`/`wheel` actions) |
| `nazar-ui-clone` | Recreate a reference web UI's layout, spacing, typography, color system, and motion feel faithfully with original assets/copy | `nazar_scan`, `nazar_capture`, `nazar_motion`, `nazar_diff` |
| `nazar-site-teardown` | Produce a detailed visual, UX, design-system, motion, accessibility, and runtime teardown of any website | `nazar_scan`, `nazar_capture`, `nazar_check`, `nazar_motion` |
| `nazar-component-polish` | Surgical single-component CSS iteration using below-fold-safe `--selector` crops, computed styles, and pixel diffs | `nazar_capture` (`--selector`), `nazar_diff` |
| `nazar-live-review` | End-to-end localhost click-to-comment human review loop (`live` -> `feedback` -> `reload` -> `decide`) | `nazar_live_status`, `nazar_live_feedback`, `nazar_live_reload`, `nazar_live_decide` |
| `nazar-auth-flow-check` | Inspect logged-in dashboards, SPAs, modals, and interactive flows safely using auth state & UI actions | `nazar_capture`, `nazar_check` (`--storage-state`, `--actions`, `--wait-for`) |
