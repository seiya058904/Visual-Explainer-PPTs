---
name: ppt-deck-authoring
description: Use when creating, drafting, or editing an HTML presentation deck in the ppt repository (layout, typography, animations, pipeline CSS/JS, overflow fixes, or upstream guizang-ppt-skill overrides).
---

# PPT Deck Authoring (Repo Overrides & Standards)

## 1. Upstream Skill Context Hygiene
- Upstream install lives at untracked `.codex/skills/guizang-ppt-skill/` (do NOT edit). Read only needed template (`assets/template.html` or `assets/template-swiss.html`), layout, and theme files; avoid bulk-reading `SKILL.md`, `references/checklist.md`, or `assets/motion.min.js`.
- Defaults (unless user specifies): Style A (rich visual) or Style B (Swiss `S01–S22` for data/methodology), 10–14 slides, audience-matched tone, local assets, offline-safe fallback fonts.

## 2. Page Copy Schema & Content Discipline
- Each slide structures cleanly across: `kicker` (≠ chrome header), `h-hero`/`h-xl` title, `lead`, body blocks (cards/steps/compare/data), `callout`/`takeaway`, `source/note`.
- Pop-sci discipline: at most 1 new term per slide, keep denominator consistent across comparisons, label illustrative photos honestly; Chinese `h-hero` ≤5 chars, `h-xl` ≤8 chars/2 lines, inspect `<br>` for accidental secondary wraps; big numbers ≤4 digits (`K/M/B`, `white-space: nowrap`).
- **Override (`SKILL.md:138`)**: when an image is unavailable, expand text to full-width flex — never leave an empty placeholder box.

## 3. Motion & Mandatory Upstream Template Bug Fixes
- Put `data-animate` on `<section>` (never `.frame`), ≥4 independent `data-anim` per slide (never wrap parent+child), narrative-aligned order.
- **CRITICAL Pipeline override** (upstream `template.html:471,1355` dims ALL `[data-anim]`): dim ONLY pipeline steps and arrows (keep title/lead bright), initialize before TDZ, ensure low-power/reduced-motion/JS-fail static readability.
- **CRITICAL Runtime fixes** (missing in upstream `template.html:1265,1296` & `template-swiss.html:2087,2112`):
  - Guard `lucide.createIcons()` in `try/catch` (`typeof lucide !== 'undefined'`) for offline safety.
  - Isolate presenter notes wheel/touch gestures via `docs/build/runtime-compat.py` (`deckGestureAllowed`) so scrolling notes doesn't flip slides.

## 4. Overflow, CSS Patterns & Gotchas
- Never mask overflow with `overflow: hidden`. Fix priority: tighten copy → adjust grid/gap → adjust figure height → adjust type scale → split slide. Scope fixes to specific slide IDs (no broad global overrides).
- `figure + stat-card` right column: `min-height: 0`, flex-shrink image before text; bottom-aligned columns need explicit bottom padding.
- Gotchas: avoid mixing conflicting `opacity` rules; set `flex: 0 0 auto` on `grid-3` children as needed; avoid `img.decode()` warmup stalls; guard SVG Chinese label clipping & dark/light ink contrast; prevent GBK garble in JS strings; check cover meta-row height at `1000×560`.

## 5. 10-Step Workflow
1. Confirm topic/audience → 2. Draft copy (`PPT 高质量文案生成 Prompt｜精简优化版.md`) → 3. Plan `page → theme → layout` → 4. Prepare local images/SVGs → 5. Build `YYYY-MM-DD-topic-slug/index.html` from upstream template + repo overrides → 6. Run `docs/build/check.py` → 7. Hand off to `.agents/skills/ppt-deck-qa/SKILL.md` for full browser QA → 8. Fix visually → 9. Present Pending deck to user → 10. Export to `ppt-collection/` ONLY after explicit user approval.
