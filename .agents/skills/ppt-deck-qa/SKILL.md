---
name: ppt-deck-qa
description: Use when verifying, browser-testing, auditing, or exporting a presentation deck in the ppt repository (browser-qa.mjs, validate-swiss-deck, validate-presenter-mode, export-standalone.py).
---

# PPT Deck Browser QA & Standalone Export

## 1. Pre-Browser Static & Upstream Validators
- Draft-marker leak scan (not enforced by CI): `rg -n "待核实|\[必填\]" index.html images/` — never delete a `待核实` caveat without verifying the underlying source.
- Structure check: `python docs/build/check.py <deck-dir>`
- Style B decks: `node .codex/skills/guizang-ppt-skill/scripts/validate-swiss-deck.mjs <deck>/index.html`
- Presenter mode: `node .codex/skills/guizang-ppt-skill/scripts/validate-presenter-mode.mjs <deck>/index.html` and `node docs/build/test-presenter.mjs`

## 2. Real Browser Visual & Geometry QA
- Serve via local `http.server` with cache-buster query; verify isolated tab and restore dynamic mode after low-power checks (note embedded panels can throttle rAF).
- Mandatory viewports: `1600×900`, `1280×720`, `1000×560`, plus wide-short (`1920×900`, `1536×730`, `1280×600`). Check real text bounds, ancestor clipping, offline fallback fonts, cover meta-row at `1000×560`, and 4 pipeline states.
- Scripts:
  - `node docs/build/browser-qa.mjs` (pass `--manifest` for targeted decks — default `PENDING_DECKS` is stale). **Screenshot gotcha**: `-pipeline.png` captures next slide; inspect `-pipeline-initial` / `-stepNN` / `-complete`.
  - `node docs/build/test-approved-layout.mjs` (tests `1920×900` & `1280×600`), `node docs/build/test-pending-layout.mjs` (no-op when `pending === 0`), `node docs/build/test-offline.mjs`.

## 3. Authorized Standalone Export & Recovery
- Only after explicit user approval: `python docs/build/export-standalone.py <deck-dir>` (`--stage`, `--out-dir`, `--check-only`, `--output-name` supported); run `python -m unittest docs/build/test_export_standalone.py` if exporter changed.
- On export failure/rollback, verify original `ppt-collection/` files are intact before touching `.standalone-*/recovery.json`. Re-run offline QA on the exported single HTML.
