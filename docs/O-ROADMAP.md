# O — Implementation Roadmap

Each sub-project gets its own spec → plan → implementation cycle. Nothing below
is scheduled in calendar time, because estimates made before the first line of
code are fiction; the ordering and the exit criteria are the useful parts.

---

## Dependency graph

```
P0 foundations
 ├─▶ P1 assets ──┐
 ├─▶ P3 album spec ──┐
 │                   ├─▶ P2 canvas ──▶ P5 export ══▶ ▓ FIRST SHIPPABLE ▓
 │                   │                    │
 │                   └─▶ P4 layout ───────┤
 │                          │             │
 │                          ├─▶ P7 typography
 │                          ├─▶ P6 preflight
 │                          └─▶ P8 AI
 │                                │
 └─────────────────────────────▶ P9 proofing bridge
                                  P10 commercial shell
```

---

## P0 — Foundations
**Builds:** document model, transforms, command dispatcher and history, project
bundle read/write, journal and snapshot autosave, recovery, migrations.
**No UI.**
**Exit:** property tests pass — invertibility, save round-trip, journal replay,
migration chains. `SIGKILL` fault injection loses ≤ 2 s. Runs headless.
**Why first:** every later sub-project mutates the document. Building this second
means retrofitting undo, which never fully succeeds.

## P1 — Asset pipeline
**Builds:** `aura-ingest`, catalog schema, job queue and leasing, decode for the
five formats, derivative pyramid, EXIF, filesystem watcher, relink, offline
handling.
**Exit:** 3,000 assets ingested at budget B7; corrupt files quarantined without
killing the editor; external edits detected; relink works across a renamed volume.

## P3 — Album spec and lab specs
**Builds:** `AlbumSpec`, geometry solving (bleed, trim, safe area, gutter,
spine), lab-spec schema, loader, validator, authoring UI.
**Exit:** geometry unit tests; a spec authored in-product round-trips; page-count
rules enforced.
**Why before the canvas:** the canvas draws a spread, and a spread has no
geometry until this exists.

## P2 — Canvas editor
**Builds:** the QML shell, scene-graph canvas item, texture cache, selection,
transforms, snapping, guides, overlays, crop mode, z-order, align/distribute,
groups, spread operations, keyboard model, command palette.
**Exit:** budgets B1–B5 and B11–B12 met on both reference machines. Every command
in the palette and bindable. 80% of operations reachable by keyboard.

## P5 — Export
**Builds:** `aura-render`, Lanczos resampler, LittleCMS colour pipeline, JPEG /
TIFF / PDF / PDF-X encoders, presets, naming templates, parallel and resumable
export, verification pass.
**Exit:** golden-image corpus passes; macOS and Windows byte-identical; PDF/X
conformance verified; budget B9 met.

### ▓ First shippable vertical ▓
Import → configure → place manually → export print-ready files. A photographer
can design and deliver an album. **Everything above this line is unavoidable;
everything below it is leverage.**

## P4 — Layout engine
**Builds:** template grammar, generation, scoring, candidate cache, style
profiles, auto-build, distribution and sequencing, A/Q/S/W cycling, candidate
strip, saved templates, reflow to a new album size.
**Exit:** budget B3 (< 16 ms cycling) and B8 met; reflow idempotent; weights
calibrated against at least 10 real albums, not assumed.

## P7 — Typography
**Builds:** text engine on HarfBuzz, full control set, OpenType features,
paragraph and character styles, overflow detection, font embedding and subsetting.
**Exit:** preview and export agree on line breaks for the corpus; missing fonts
never silently substitute.

## P6 — Preflight
**Builds:** the check framework, all fifteen checks in
[B](B-FEATURE-INVENTORY.md) §9, one-click fixes, the preflight dock, export
report.
**Exit:** 100% of seeded defect classes caught with correct severity and element
([N](N-TESTING-STRATEGY.md) §4).

## P8 — On-device AI
**Builds:** ONNX Runtime integration in `aura-ingest`, the four models,
subject-aware crop solving, layout scoring terms, near-duplicate grouping, scene
grouping, model versioning.
**Exit:** CPU reference path matches accelerated providers within tolerance;
every feature degrades correctly when inference is absent; total model size ≤ 60 MB.

## P9 — Auralense proofing bridge
**Builds:** structured publish, element-anchored comments, round tracking,
approval state, PDF fallback.
**Exit:** a comment made in Auralense selects the correct element in the editor;
degrades to PDF upload when the structured endpoint is unavailable.
**Requires:** a corresponding Auralense-side change — treat as a joint milestone,
not a unilateral one.

## P10 — Commercial shell
**Builds:** start window, preferences, entitlement module, update channel,
crash reporting, onboarding, sample project, design system application,
installers, signing, notarization.
**Exit:** clean install and update on both platforms; LGPL compliance artefacts
published; entitlement offline-tolerant and non-destructive.

---

## Milestones

| M | Definition | Proves |
|---|---|---|
| **M1** | P0 + P1: import 3,000 images, browse, no editor | The data foundation holds at scale |
| **M2** | + P3 + P2: design a spread by hand, undo everything | The editor is real |
| **M3** | + P5: **first shippable vertical** — a printable album | The product has a floor |
| **M4** | + P4: auto-build an album in under 15 minutes | Criterion S1 |
| **M5** | + P7 + P6: typography and preflight | It is professional |
| **M6** | + P8: subject-aware crop and layout scoring | The differentiator |
| **M7** | + P9 + P10: proofing and shippable build | It is a product |

**M3 is the milestone that matters.** Before it, there is no product. After it,
every subsequent milestone improves something that already works — which is the
condition under which a large project stays finishable.

---

## Sequencing principles

1. **Nothing is built before the thing it mutates.** P0 precedes everything.
2. **Every milestone is demonstrable to a photographer.** If it cannot be shown, it is not a milestone.
3. **The performance budget is enforced from P2 onward**, not measured at the end. Retrofitted performance in a canvas application is a rewrite.
4. **No large rewrites.** Later sub-projects extend earlier ones through defined interfaces. If a sub-project requires rewriting an earlier one, the interface was wrong and that is the thing to fix.
