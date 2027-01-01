---
name: nazar-component-polish
description: Iteratively polish a single UI component (navbar, card, modal, form, hero) using nazar --selector crops, computed CSS styles, and pixel-by-pixel diffs without wasting tokens on full-page captures.
---

# Nazar Surgical Component Polish

Use this skill when refining spacing, alignment, typography, borders, or states of a specific UI component.

## Step-by-Step Workflow

### 1. Baseline Capture of the Target Component
```sh
nazar capture <LOCAL_URL>   --selector "<CSS_SELECTOR>"   --color-scheme both   --wait-idle   -o .nazar/comp-before   --json
```

Review:
- `.nazar/comp-before/element.png` (high-detail cropped view of only that component)
- `element_styles` JSON (`display`, `position`, `width`, `height`, `padding`, `margin`, `gap`, `font_family`, `font_size`, `color`, `background_color`, `z_index`).

If the component requires an interaction to appear (e.g. a modal, dropdown, hover spotlight, or scrolled section), pass `--actions` (supports `click`, `type`, `hover`, `move`, `wheel`, `scroll`, `wait`):
```sh
nazar capture <LOCAL_URL>   --actions '[{"kind":"click","selector":"#open-modal"}]'   --selector ".modal-dialog"   -o .nazar/comp-before   --json
```

`--selector` uses instant scroll + CDP `captureBeyondViewport` clip, so below-the-fold and taller-than-viewport sections capture accurately without manual scrolling.

### 2. Apply Targeted CSS / Markup Edits
Make focused changes directly informed by `element_styles` (e.g. uneven padding, wrong `font_size`, missing `gap`, low contrast, or `z_index` collision).

### 3. Re-Capture & Run Pixel Diff
```sh
nazar capture <LOCAL_URL>   --selector "<CSS_SELECTOR>"   --color-scheme both   --wait-idle   -o .nazar/comp-after   --json

nazar diff .nazar/comp-before/element.png .nazar/comp-after/element.png   -o .nazar/comp-diff.png   --tolerance 2   --allow-resize   --json
```

### 4. Verify Change Actually Happened
- If `mismatched_pixels == 0`, your CSS edit was overridden by specificity, wrong class name, or uncompiled stylesheet — inspect `element_styles` to see what actually computed.
- If `changed_percent > 0`, inspect `.nazar/comp-after/element.png` and `.nazar/comp-diff.png` to confirm the exact visual change is clean with zero side effects.
