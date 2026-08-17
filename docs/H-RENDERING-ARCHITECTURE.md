# H — Rendering Architecture

All **RECOMMENDED** unless cited otherwise.

---

## 1. The two-path rule

One document, two renderers, different contracts.

| | **Preview** (`aura-app`) | **Export** (`aura-render`) |
|---|---|---|
| Engine | Qt Quick scene graph → RHI | `QPainter` raster, software only |
| Backend | Metal (macOS), D3D12 (Windows) | None. No GPU, ever |
| Source | `proxy` derivative, 2560 px | Original file, full resolution |
| Resampling | GPU bilinear/mip | **Lanczos-3 with box prefilter**, ours |
| Colour | Display-profile transform | Full ICC transform via LittleCMS |
| Contract | Fast, and honest about layout | Exact, reproducible, platform-independent |
| Links | Qt Quick, Qt Gui | **Qt Gui only** — no Qt Quick, no display server |

**Why export must not use the GPU.** GPU rasterization varies by driver, vendor
and OS. An album exported on the designer's Mac and re-exported on the studio's
Windows machine must be identical, because the second one is often the one that
goes to the lab. Software raster is slower and completely deterministic, and
export is not an interactive operation. This also makes export testable in CI
with no display and no GPU — see [N](N-TESTING-STRATEGY.md) §3.

---

## 2. Preview path

### 2.1 Scene graph, not painted items

**OBSERVED:** `QQuickPaintedItem` renders through an indirect 2D surface —
software rasterization or an FBO — making it a two-step operation
([Qt docs](https://doc.qt.io/qt-6/qtquick-visualcanvas-scenegraph.html)).

**RECOMMENDED:** the canvas is a custom `QQuickItem` that builds
`QSGGeometryNode`s with `QSGTexture` in `updatePaintNode`, one node per element,
retained across frames and updated only for elements whose `affectedIds` changed.
`QQuickPaintedItem` is prohibited for canvas content. It is acceptable for
low-frequency chrome only.

This matters because the two-step path is the single most common reason Qt
canvases feel sluggish, and sluggishness on large projects is an **OBSERVED**
complaint about this product category.

### 2.2 Texture management

- Textures are uploaded from the `proxy` derivative, not the original.
- Uploads happen on the scene-graph thread from pre-decoded buffers prepared by a worker; decode never blocks the render thread.
- An LRU texture cache is bounded by **VRAM budget**, not item count. Off-screen spreads release textures and re-upload on approach.
- Placement shows the `thumb` immediately, then swaps to `proxy` when ready — visible progress rather than a blank frame ([E](E-INTERACTION-SPEC.md) §3 rule 1).
- Mipmaps are generated for proxies so zoomed-out grid views do not alias.

### 2.3 What preview deliberately does not promise

Preview is not a soft proof. It shows layout, crop and composition truthfully; it
does not promise the exact colour or the exact resampling of the printed result.
Where that distinction matters — the low-resolution overlay, the gutter-safety
overlay, effective-DPI readout — the answer comes from the **document model**,
computed in millimetres, not from what the preview happens to look like.

---

## 3. Export path

### 3.1 Pipeline

```
document + export preset
  → page/spread geometry solved in mm
  → for each element, in z-order:
      load original (streamed, scaled decode where the target is smaller)
      apply orientation, flip, image rotation
      apply crop in normalized source space
      resample to target pixel size          ← Lanczos-3 + box prefilter
      apply ICC transform                    ← LittleCMS
      composite into the page buffer
  → text: shaped with HarfBuzz, rasterized at target DPI
  → encode: JPEG | TIFF | PDF | PDF/X
  → verify: re-open the written file, check dimensions, profile, page count
```

The verify step is not optional. An export that is not read back is a claim, not
a result.

### 3.2 Resampling — where quality is won

**OBSERVED:** `QPainter`'s `SmoothPixmapTransform` is bilinear.

Bilinear downscaling of a 45 MP frame to print size aliases visibly on hair,
lace, fabric weave and foliage — precisely the content of wedding photography.
**RECOMMENDED:** implement separable **Lanczos-3** with a box prefilter for
large reduction ratios (prefilter first when the ratio exceeds ~3×, to avoid
Lanczos ringing on aggressively downscaled input), in linear light, at 16-bit
intermediate precision.

This is a genuine differentiator that costs perhaps 400 lines of well-tested
code, and it is the difference between an export that satisfies a lab and one
that comes back as a reprint.

### 3.3 Colour management

**OBSERVED:** `QColorSpace` supports RGB or Gray ICC profiles only. **OBSERVED:**
since Qt 6.8, `QPdfWriter` supports RGB/CMYK/Gray/Auto colour modes and ICC
output intent via `QPdfOutputIntent`.

**INFERRED:** Qt alone cannot deliver a colour-managed CMYK path, because no
CMYK profile can be represented in `QColorSpace`.

**RECOMMENDED:** LittleCMS owns all colour transforms. Qt is used for geometry
and encoding only. Pipeline: tag every asset with its embedded profile (assume
sRGB when untagged, and say so in the export report) → transform to the export
preset's working space with the preset's rendering intent → embed the output
profile. Black point compensation on by default for perceptual and relative
colorimetric intents.

Soft proofing against a lab profile is **OPTIONAL**, post-v1, and must be
explicitly labelled as an approximation because it is bounded by the accuracy of
the user's monitor profile.

### 3.4 PDF

Default **PDF/X-3 with ICC-tagged RGB**. Reasoning is independent of, and
agrees with, the **OBSERVED** category norm: X-1a would force us to separate to
CMYK without knowing the press, and X-4's live transparency buys nothing because
we flatten before writing.

**UNKNOWN, and a required spike:** whether `QPdfWriter` embeds per-image ICC
profiles correctly for raster-heavy pages and produces conformant X-3 output. If
it does not, `render/` writes PDF directly — a well-understood format for our
narrow needs (one image XObject per element, one embedded profile, no
transparency groups). Tracked in [P](P-RISK-REGISTER.md) as R4.

### 3.5 Bleed, trim, gutter

The export canvas is `trim + bleed` on the outer edges. For facing-page spreads
exported as one file, the inner bleed collapses at the gutter and the two page
trims meet. Full-bleed elements are extended into the bleed by the spec's amount.
Overlays — safe area, guides, gutter band — are preview-only constructs and are
structurally incapable of reaching the export path, because `aura-render` has no
concept of them.

### 3.6 Parallelism

Spreads are independent, so export is embarrassingly parallel: *N* `aura-render`
processes, *N* = cores − 1, each leasing spread jobs from the catalog queue. A
crash on one spread fails that spread, retries once, and reports precisely —
it does not fail the album. Export is resumable: completed spreads are recorded,
so a cancelled 300-spread export resumes rather than restarts.

Memory per process is bounded by the largest single page buffer. A 12×36″ spread
at 300 dpi is 3,600 × 10,800 px; at 16-bit RGBA that is ~311 MB for the buffer
plus the largest decoded source. The worker count is therefore derived from
**available RAM and page size**, not from core count alone.

---

## 4. Text rendering

Both paths shape with HarfBuzz — the same shaping, so preview and print agree on
line breaks, which is the failure mode that produces "it looked fine on screen".

Preview rasterizes glyphs at screen DPI with subpixel positioning and hinting
appropriate to the platform. Export rasterizes at target DPI with hinting **off**
and full subpixel positioning, because hinting is a screen-legibility technique
that distorts letterforms at print sizes.

Fonts used in a document are subset and embedded into the bundle so reopening on
another machine is faithful. A missing font is a preflight **error**, never a
silent substitution — silent substitution reflows text and the user finds out
from the lab.

---

## 5. Determinism guarantees

Asserted in CI ([N](N-TESTING-STRATEGY.md) §3):

1. The same document and preset produce **byte-identical** output on macOS and Windows.
2. Output is invariant to worker count, machine load and export order.
3. Output is invariant to the GPU present, since export never touches one.
4. Floating-point geometry is computed in `double` and rounded to device pixels at exactly one place in the pipeline, with a documented rounding rule.

Guarantee 1 is the one that lets a studio export from any machine and trust the
result, and it is worth every constraint above.
