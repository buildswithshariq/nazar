---
name: nazar-auth-flow-check
description: Audit authenticated dashboards, multi-step SPA states, modals, and interactive UI flows using nazar auth flags (--storage-state, --cookie, --header), smart waits, and UI actions without leaking secrets.
---

# Nazar Authenticated & Interactive Flow Audit

Use this skill when inspecting pages behind login (dashboards, admin panels, settings, checkout) or interactive client-side states (tabs, drawers, search results, modals).

## Security Rules
- Never hardcode real production tokens/cookies in source code, git commits, or chat logs.
- Always pass auth via `--storage-state <LOCAL_FILE>` (gitignored), `--cookie`, or `--header` at runtime, and verify `.nazar/` is in `.gitignore`.

## Step-by-Step Workflow

### 1. Capture Authenticated Dashboard State
Using a local storage-state JSON (`{"cookies":[...],"localStorage":{...}}`) or header/cookie flags:
```sh
nazar capture http://localhost:3000/dashboard   --storage-state .nazar/auth-state.json   --wait-idle   --wait-text-gone "Loading..."   --color-scheme both   --fail-on-issues   --json   -o .nazar/dashboard-qa
```

Or with Bearer/session headers:
```sh
nazar capture http://localhost:3000/dashboard   --header "Authorization: Bearer $DEV_TOKEN"   --cookie "session_id=$DEV_SESSION"   --wait-for "[data-testid='dashboard-loaded']"   --json   -o .nazar/dashboard-qa
```

### 2. Test Interactive UI States with `--actions`
Drive modals, dropdowns, forms, or tabs before capture:
```sh
nazar capture http://localhost:3000/dashboard   --storage-state .nazar/auth-state.json   --wait-idle   --actions '[
    {"kind":"click","selector":"#new-project-btn"},
    {"kind":"wait","ms":300},
    {"kind":"type","selector":"input[name=title]","text":"Demo Project"}
  ]'   --selector "[role='dialog']"   --json   -o .nazar/modal-qa
```

### 3. Filter Intentional Noise with `.nazarignore`
If third-party analytics or intentional pre-login `401` checks clutter `failed_requests`, create a project `.nazarignore`:
```text
ignore-401
domain:analytics.example.com
```

### 4. Verify No Silent Auth / API Regressions
Confirm:
- Zero unexpected `401`/`403`/`500` responses in `failed_requests`
- Zero `console_errors` or uncaught exceptions in interactive states
- Modal/drawer fits cleanly within `390x844` mobile viewport (`has_horizontal_overflow == false`) with accessible `<label>`s and `>= 44x44px` tap targets.
