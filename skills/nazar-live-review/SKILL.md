---
name: nazar-live-review
description: Run a human-in-the-loop localhost UI review cycle using nazar live, reading click-to-comment feedback JSON and element crops, applying targeted code fixes, reloading with pixel diffs, and tracking approval status.
---

# Nazar Localhost Click-to-Comment Review Loop

Use this skill when the user is reviewing a local dev server (`localhost`, `127.0.0.1`, `[::1]`) with `nazar live` and leaving visual click-to-comment notes.

## Step-by-Step Workflow

### 1. Check Session Status & Read Pending Feedback
Use MCP tools `nazar_live_status` and `nazar_live_feedback` (or CLI):
```sh
nazar status -o .nazar/live --json
nazar feedback -o .nazar/live --json
```

For each pending item (`fb-1`, `fb-2`, ...), inspect:
- `selector` (exact DOM target clicked by the human)
- `viewport` (`desktop` or `mobile`) and `bounding_box`
- `comment` (the human's requested change)
- `crop` PNG and `before` PNG

### 2. Locate Source Code & Apply Clean Fixes
- Map each `selector` + `comment` to the corresponding component/stylesheet in the codebase.
- Fix all pending items cleanly without breaking adjacent layout or the opposite viewport (desktop vs mobile).

### 3. Reload & Generate Visual Diffs
Trigger `nazar_live_reload` (or CLI):
```sh
nazar reload -o .nazar/live --json
```

Review the refreshed `after` screenshots, `diff` PNGs, `diff_percent`, and updated issue counts for every item:
- Verify `diff_percent > 0` for every fixed item.
- Verify no new console errors or horizontal overflow were introduced.

### 4. Present Diff Summary & Request Approval
Report each `fb-*` item with: what changed in code, `diff_percent`, and whether any issues remain.
Do NOT auto-approve on the user's behalf unless explicitly instructed — let the user approve/reject from the in-page Notes drawer or via:
```sh
nazar decide fb-1 --approve --note "Looks good" -o .nazar/live
```
