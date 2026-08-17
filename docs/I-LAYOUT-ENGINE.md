# I — Layout Engine

Entirely original. We did not determine, and did not attempt to determine, any
reference product's layout algorithm, scoring function or template geometry —
those remain **UNKNOWN** and are not relied upon anywhere below.

---

## 1. Requirement

Given *n* photographs and a page of known geometry, produce a ranked set of
layouts that a professional designer would accept, fast enough that browsing
alternatives feels instantaneous.

The **INFERRED** finding that drives the whole design: the reference product
binds separate keys to cycle layouts on the left and right page independently.
That means **the page is the layout unit** and that cycling is instantaneous,
which in turn means candidates are precomputed and cycling is an array index —
never a computation on the keystroke.

---

## 2. Template grammar, not a template file

A fixed template library caps quality at whatever was drawn by hand and fails on
unusual aspect ratios. A pure solver produces layouts that are balanced and
soulless. We use a **generative grammar with designed constraints**, and treat
hand-authored templates as favourites layered on top.

A page area is recursively subdivided:

```
Layout  := Cell
Cell    := Frame
         | HSplit(Cell, Cell, ratio, gap)
         | VSplit(Cell, Cell, ratio, gap)
         | Grid(rows, cols, gap)
         | Feature(Frame, Cell)      one dominant frame plus a subordinate group
```

Ratios are drawn from a constrained set rather than a continuum: 1:1, 1:1.618
and its inverse, 2:3, 3:5, 1:2, 1:3. Continuous ratios generate infinite
near-identical layouts and no additional quality — designers do not perceive the
difference between 0.61 and 0.63, but they do perceive an unmotivated ratio.

Gaps derive from the style profile and are quantized to a spacing scale, so
spacing is consistent within a layout by construction rather than by scoring.

Enumeration is bounded: maximum depth 4, maximum 12 frames per page, with
symmetry and repetition pruning applied during generation. This keeps candidate
generation for a page in the low milliseconds.

---

## 3. Pipeline

```
selection ──▶ classify ──▶ distribute ──▶ generate ──▶ score ──▶ rank ──▶ cache
```

### 3.1 Classify

Per image, from ingest ([K](K-AI-ARCHITECTURE.md)): aspect class (panoramic,
landscape, square, portrait, tall), subject box union, face boxes, saliency
centroid, quality score, capture time, perceptual hash.

### 3.2 Distribute

Assign images to spreads before laying any out. Inputs: capture-time ordering,
scene-group boundaries, the target page count, and the style profile's density.
Rules: never split a scene group across a spread boundary when it can be avoided;
place high-quality, high-hierarchy images at scene openings; respect the album's
page-count rule exactly.

If the target page count cannot be met at the profile's density, the user is
offered explicit choices — more pages, higher density, or fewer photographs —
and is never silently given a violated album.

### 3.3 Generate

Enumerate grammar-valid layouts for the page's photo count, pruned during
generation, not after.

### 3.4 Score

Weighted sum, all terms normalized to 0..1, **lower is better**.

| Term | What it measures | Default weight |
|---|---|---|
| `subjectSafety` | Faces or subjects cut by a frame edge, or inside the gutter band | **0.30** |
| `aspectFit` | How far each image must be cropped from its natural aspect | 0.20 |
| `balance` | Deviation of visual-weight centroid from the optical centre | 0.15 |
| `hierarchy` | Whether the highest-quality image occupies the dominant frame | 0.12 |
| `whitespace` | Deviation from the profile's target margin/content ratio | 0.10 |
| `repetition` | Similarity to the layouts of the two adjacent spreads | 0.08 |
| `resolution` | Effective DPI headroom at print size | 0.05 |

`subjectSafety` carries the largest weight deliberately: a beautifully balanced
page that clips the bride's forehead is a failure, and no amount of balance
compensates. It is scored as a **hard gate above a threshold** rather than a
smooth cost — layouts that cut a detected face at a frame edge, or place one
inside the gutter band, are discarded before ranking rather than merely
penalised.

Visual weight is computed as `frameArea × (0.7 + 0.3 × normalizedContrast)` —
larger and higher-contrast images pull the eye more. It is a heuristic, and it is
labelled as one.

### 3.5 Rank and cache

Keep the top **12** candidates per page, deduplicated by structural signature so
cycling never shows the same arrangement twice. Store them in the catalog keyed
by `(pageId, photoSet, styleProfile, specVersion)`. Invalidate on any change to
those four. **This cache is what makes A/Q/S/W instantaneous.**

---

## 4. Style profiles

The opinion the engine would otherwise lack, given the format-agnostic decision.

```
StyleProfile
  density          images per page: target, min, max
  symmetryBias     0 = asymmetric, 1 = strictly symmetric
  marginRatio      content : margin
  gapScale         spacing scale, mm
  featureFrequency how often a spread gets one dominant image
  fullBleedRate    proportion of spreads using edge-to-edge imagery
  gutterPolicy     avoid | allow-with-check | allow
  weightOverrides  per-term score weights
```

Profiles are user-editable, saveable, and shippable — a studio can codify its
house style, and a designer working for several studios can switch between them
in one action. Three ship by default (RECOMMENDED starting points, to be
calibrated against real albums before release, not assumed correct):
**Editorial** (sparse, asymmetric, generous margins), **Classic** (symmetric,
moderate density, even margins), **Narrative** (dense, mixed hierarchy, frequent
full-bleed).

---

## 5. Explainability

Every generated layout can state why it was chosen: which images were considered
dominant, which candidates were rejected and on which term, and what the crop
was solved against. Surfaced on demand, not by default.

This is a product principle ([A](A-PRD.md) §6.2), and it is also the mechanism
by which the weights get calibrated: a designer who can see *why* a layout was
picked can tell us the scoring is wrong, which is the only way we will find out.

---

## 6. Crop solving

Given an image and a frame aspect:

1. Start from the subject box union, expanded by the profile's breathing room.
2. If the subject box cannot fit the frame aspect, expand along the frame's long axis toward the saliency centroid.
3. Clamp within the source bounds.
4. Check face-edge proximity; if a face lies within a margin of an edge, shift the crop to clear it, and if that is impossible, reduce the score and flag it for preflight.
5. Record `focalPoint` so the crop is re-solvable when the frame aspect changes.

Manual crop always wins and is never re-solved automatically. A tool that
silently re-crops a designer's deliberate choice will be uninstalled, and
rightly.

---

## 7. Reflow to another album size

The capability that justifies millimetre geometry ([C](C-USER-JOURNEYS.md) J4).

For each spread: preserve the layout's *structure* (the grammar tree, ratios and
relative hierarchy), re-derive margins and gaps from the new spec, re-solve every
crop against the new frame aspects with subject safety re-checked, and re-run
preflight. Where a structure cannot survive the new aspect — a panoramic layout
reflowed to a square album — the spread is re-generated from its photo set and
flagged for review rather than distorted.

---

## 8. Performance budget

| Operation | Budget |
|---|---|
| Generate + score candidates, one page, 6 images | < 40 ms |
| Auto-build, 60 spreads, 400 images | < 20 s, progressive, cancellable |
| Cycle to next candidate (cache hit) | **< 16 ms** |
| Reflow a 60-spread album to a new size | < 30 s |

Asserted in CI. The 16 ms figure is the one the product lives or dies by, because
it is the one the designer feels several hundred times per album.
