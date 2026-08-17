# K — AI Architecture

On-device, in v1. Every model runs inside `aura-ingest` via ONNX Runtime, at
import time, writing results to the catalog.

---

## 1. Governance

AuraAlbums adopts the Auralense AI governance standard, adapted for a desktop
product. The three clauses that bind hardest here:

1. **The model reports observations; the product prices them.** A model emits a typed observation — `face.detected`, `subject.salient`, `image.low-sharpness`, `pair.near-duplicate` — not a confidence number shown to the user. Weights live in a table we control and can recalibrate.
2. **Guess where to look, never what you will find.** Inference may choose *what to consider* — which crop to propose, which layouts to rank first. It may never assert a fact the user will rely on without a check they can see.
3. **The boundary is egress.** Every model runs locally. No customer image, derivative, embedding or metadata leaves the machine for inference. Ever, under any product tier.

Clause 3 is stronger here than in Auralense because the input is not guest
uploads but a photographer's unpublished client work, held under contract.

**Deliberately excluded from v1: face recognition.** We detect *that* a face is
present and where it is. We do not compute identity embeddings, do not cluster by
person, and do not store anything from which a face could be re-identified. A
face match is an identity claim, and the album designer does not need one to
avoid cropping a chin.

---

## 2. Models

All bundled, versioned, quantized where accuracy permits.

| Model | Purpose | Output | Approx. size |
|---|---|---|---|
| Face detection | Avoid cutting faces; hierarchy hints | Boxes + 5 landmarks | ~5 MB |
| Subject/saliency | Focal point for crop solving | Saliency map → box + centroid | ~15 MB |
| Quality scoring | Sharpness, exposure, eyes-closed hint | Scalars 0..1 | ~20 MB |
| Perceptual hash | Near-duplicate detection | 64-bit hash | none (classical DCT pHash) |

**Total budget: ≤ 60 MB.** Well under the 100–300 MB originally assumed, because
these are all small, well-established task classes and none needs a large
backbone. Installer impact is modest and stated in the release notes.

Execution providers: CoreML on macOS, DirectML on Windows, CPU everywhere as the
guaranteed fallback. **The CPU path is the reference implementation** — accelerated
providers must produce results within a stated tolerance of it, verified in CI,
because a crop that differs by platform is a determinism bug.

---

## 3. Per-feature specification

Each feature states Input → Processing → Output → User control → Failure handling,
as required.

### 3.1 Subject-aware cropping

- **Input:** decoded proxy, target frame aspect.
- **Processing:** union of face boxes ∪ saliency box, expanded by the style profile's breathing room; solve the crop per [I](I-LAYOUT-ENGINE.md) §6.
- **Output:** a crop rect and a `focalPoint`, both written to the document as ordinary editable values.
- **User control:** every crop is a normal document value the designer can drag. **Manual crops are never re-solved automatically.** A "re-solve" action exists and is explicit.
- **Failure:** no faces and no confident saliency → centre crop, exactly as a naive tool would, and no claim is made. Never a worse outcome than having no model.

### 3.2 Layout scoring

- **Input:** subject boxes, quality scores, frame geometry.
- **Processing:** the `subjectSafety`, `hierarchy` and `resolution` terms in the scoring function.
- **Output:** candidate ranking.
- **User control:** style-profile weight overrides; any candidate can be chosen regardless of rank; the ranking is explainable on demand.
- **Failure:** missing inference → those terms drop out and the remaining geometric terms renormalize. The engine degrades to a purely geometric layout engine, which is a working product, not a broken one.

### 3.3 Near-duplicate detection

- **Input:** perceptual hashes across the project.
- **Processing:** Hamming distance below a threshold groups images.
- **Output:** duplicate-group badges in the browser; a preflight warning when near-duplicates land on facing pages.
- **User control:** groups are advisory; nothing is hidden, merged or deleted.
- **Failure:** over-grouping is visible and dismissible. **Nothing is ever removed from the selection automatically** — a photographer's near-duplicate is often a deliberate sequence.

### 3.4 Quality-assisted selection

- **Input:** sharpness and exposure scores.
- **Processing:** sort and filter hints only.
- **Output:** a sort order and an optional "review these" flag.
- **User control:** off by default. Sorting by quality is something the user asks for.
- **Failure:** scores are hints. **They never remove an image from consideration**, because a technically soft frame is sometimes the best photograph of the day, and a model has no way to know that.

### 3.5 Scene grouping

- **Input:** capture timestamps, and coarse visual similarity.
- **Processing:** time-gap segmentation with visual-similarity smoothing.
- **Output:** proposed scene boundaries used by the distribution step.
- **User control:** boundaries are editable; the designer can merge and split.
- **Failure:** falls back to pure time-gap segmentation, then to flat chronological order.

---

## 4. What we will not build

Stated so that scope does not drift into it later:

- **Automatic culling that discards photographs.** We rank; we never remove. The cost of a wrong deletion is unbounded and the benefit is a few seconds.
- **Generative fill, background replacement or face swapping.** Not our product, and a serious liability in wedding delivery.
- **Automatic caption text.** A caption naming a place or a relationship the model inferred is exactly the "confidently wrong fact" failure the governance standard exists to prevent. Captions can be *offered as templates* the photographer fills in.
- **Cloud inference at any tier.** Clause 3 admits no exception, including a paid one.

---

## 5. Versioning and recalibration

Every inference row records `model_version`. Upgrading a model invalidates
derived caches for affected assets and re-queues inference in the background;
the document is never silently changed, because crops and layouts already chosen
are the designer's decisions, not the model's.

The scoring weights in [I](I-LAYOUT-ENGINE.md) §3.4 are **unmeasured starting
points**. They must be calibrated against real albums — ours and beta users' —
before release. Shipping proposed weights as though they were measured would
reproduce precisely the error the governance standard forbids, and this document
is the place that says so.
