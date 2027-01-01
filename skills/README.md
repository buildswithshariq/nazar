# nazar Agent Skills Pack

Drop this `skills/` directory into the root of `buildswithshariq/nazar`, register it in `agy` via `~/.gemini/config/skills.json` (`{"entries":[{"path":"/path/to/nazar/skills"}]}`), or copy any skill folder into your coding agent's skills directory (e.g. `~/.gemini/config/skills/`, `.claude/skills/`, or `.cursor/skills/`).

## Included Skills (6)

| Skill | Purpose | Primary `nazar` Commands / MCP Tools |
|---|---|---|
| `nazar-responsive-qa` | Zero-overflow Desktop + Tablet + Mobile + Dark-Mode QA gate with pixel-diff verification | `nazar_capture`, `nazar_check`, `nazar_diff` |
| `nazar-ui-clone` | Recreate a reference web UI's layout, spacing, typography, and color system faithfully with original assets/copy | `nazar_scan`, `nazar_capture`, `nazar_diff` |
| `nazar-site-teardown` | Produce a detailed visual, UX, design-system, accessibility, and runtime teardown of any website | `nazar_scan`, `nazar_capture`, `nazar_check` |
| `nazar-component-polish` | Surgical single-component CSS iteration using `--selector` crops, computed styles, and pixel diffs | `nazar_capture` (`--selector`), `nazar_diff` |
| `nazar-live-review` | End-to-end localhost click-to-comment human review loop (`live` -> `feedback` -> `reload` -> `decide`) | `nazar_live_status`, `nazar_live_feedback`, `nazar_live_reload`, `nazar_live_decide` |
| `nazar-auth-flow-check` | Inspect logged-in dashboards, SPAs, modals, and interactive flows safely using auth state & UI actions | `nazar_capture`, `nazar_check` (`--storage-state`, `--actions`, `--wait-for`) |
