# Competitive Feature Matrix

Reference capability (**OBSERVED** from public sources only) versus our
implementation versus our improvement. Classes: **CORE · IMPORTANT · OPTIONAL ·
FUTURE · DIFFERENTIATOR**.

Where a reference capability is not publicly documented, the cell says
**UNKNOWN** rather than a guess.

---

## Workflow

| Capability | Reference (OBSERVED) | AuraAlbums | Our improvement | Class |
|---|---|---|---|---|
| Auto-build album | Yes — "complex algorithms and image metadata" | Generate–score–select over a template grammar | **Candidates are shown, not applied blind**; ranking is explainable | CORE |
| Layout cycling | A/Q left page, S/W right page | Same bindings, plus `L` for a candidate strip | See all twelve at once instead of cycling past the one you wanted | CORE |
| Timeline / sequencing | Yes | Capture-time + scene grouping | Scene boundaries are editable, not opaque | IMPORTANT |
| Custom template library | Yes | Yes | Templates are grammar instances, so they adapt to new album sizes | IMPORTANT |
| Cover design | Dedicated function | Cover as its own geometry in the spec | Spine width derived from a formula over page count and paper | IMPORTANT |
| Adobe round-trip (PSD/IDML) | Yes | **FUTURE** | Deliberately deferred; not v1 | FUTURE |
| Reflow to another album size | UNKNOWN | Yes | Sell a 12×36 parent and two 8×24 copies from one design | **DIFFERENTIATOR** |

## Assets

| Capability | Reference (OBSERVED) | AuraAlbums | Our improvement | Class |
|---|---|---|---|---|
| Filters | all / used / unused / missing | Same four, plus **low-resolution** and **flagged** | Low-res is visible while designing, not discovered at preflight | CORE |
| External edit detection | Yes, auto-updates | Yes, filesystem watcher | Content-addressed derivatives, so a rolled-back edit reuses the old cache | IMPORTANT |
| Relink | Implied by "missing" filter | Single / folder / by-name | Volume-UUID matching survives a renamed drive | CORE |
| Work with originals offline | UNKNOWN | Yes — proxies are sufficient | **Design on a laptop with the archive at the studio**; only export needs originals | **DIFFERENTIATOR** |
| Duplicate detection | UNKNOWN | Perceptual hash grouping | Advisory only; nothing is auto-removed | IMPORTANT |

## Editing

| Capability | Reference (OBSERVED) | AuraAlbums | Our improvement | Class |
|---|---|---|---|---|
| Image editing | Deliberately minimal — tone only, defers to Lightroom/Photoshop | Same boundary | We adopt this scope decision; it is correct | CORE |
| Focus point / opacity / borders | Stated on the features page | Yes | Numeric entry with units and arithmetic on every field | CORE |
| Crop | UNKNOWN in detail | Non-destructive, normalized to source | **Face overlay while cropping** — you see what you are about to cut | CORE |
| Subject-aware crop | UNKNOWN | On-device, at ingest | Runs locally; no image leaves the machine | **DIFFERENTIATOR** |
| Text formatting | **OBSERVED complaint: very limited** | Full engine on HarfBuzz | OpenType features, paragraph and character styles, real units | **DIFFERENTIATOR** |
| Align / distribute / group / lock | UNKNOWN | Full set | All keyboard-bound | IMPORTANT |
| Undo granularity | UNKNOWN | Merge-keyed commands | One drag is one undo, not forty | CORE |

## Keyboard

| Capability | Reference (OBSERVED) | AuraAlbums | Our improvement | Class |
|---|---|---|---|---|
| Documented shortcuts | 12 | ~50 defaults | **Every command bindable and in a command palette** | **DIFFERENTIATOR** |
| Panel toggles | ⌘⌥1/2/3 | Same, extended to 5 panels | Convention preserved rather than gratuitously changed | IMPORTANT |
| Customisable bindings | UNKNOWN | Yes, exportable | A studio standardises across machines | **DIFFERENTIATOR** |

## Print and export

| Capability | Reference (OBSERVED) | AuraAlbums | Our improvement | Class |
|---|---|---|---|---|
| Formats | JPG, PDF, PDF/X-3, PSD, IDML | JPEG, TIFF, PNG, PDF, PDF/X-3, PDF/X-1a | TIFF and X-1a for labs that require them; PSD/IDML deferred | CORE |
| Lab specifications | 170+ built in | User-authorable, shareable, versioned data files | **A new lab never requires a product release** | **DIFFERENTIATOR** |
| Resampling quality | UNKNOWN | Lanczos-3 + box prefilter, linear light, 16-bit | Visibly better on hair, lace and foliage than bilinear | **DIFFERENTIATOR** |
| Colour management | UNKNOWN beyond PDF/X-3 | LittleCMS throughout, embedded profiles | Export report states exactly what was assumed and applied | IMPORTANT |
| Cross-platform identical output | UNKNOWN | **Byte-identical, asserted in CI** | Export from any studio machine and trust it | **DIFFERENTIATOR** |
| Preflight | Safety checks; reprint guarantee offered | 15 checks with severities and one-click fixes | Face-in-gutter and face-clipped checks; export report as proof | **DIFFERENTIATOR** |
| Resumable / parallel export | UNKNOWN | Yes, per-spread jobs | A cancelled 300-spread export resumes rather than restarts | IMPORTANT |

## Proofing

| Capability | Reference (OBSERVED) | AuraAlbums | Our improvement | Class |
|---|---|---|---|---|
| Cloud proofing | Yes, in-product feedback | Publish to Auralense | **Comments anchor to elements, not pages** | **DIFFERENTIATOR** |
| Revision rounds | Yes | Yes, from version history | Round state derives from the project, not a separate system | IMPORTANT |
| Offline proof | UNKNOWN | Proof PDF | Works with no account and no connection | CORE |

## Platform and system

| Capability | Reference (OBSERVED) | AuraAlbums | Our improvement | Class |
|---|---|---|---|---|
| Framework | Qt 6 (Windows 2025.3.1, macOS 2025.6.0) | Qt 6 | Same proven runtime | — |
| Apple Silicon native | Added mid-2025 | **Day one** | Native on both architectures from first release | IMPORTANT |
| Performance at scale | **OBSERVED complaint: sluggish on large projects** | 12 budgets asserted in CI | A regression is a build failure, not a support ticket | **DIFFERENTIATOR** |
| Crash resilience | Troubleshooting is the 3rd-largest doc category | 3-process split; editor never opens an original | A corrupt file cannot kill the editor | **DIFFERENTIATOR** |
| Autosave / recovery | UNKNOWN | Journal + snapshot, ≤ 2 s loss | Recovery asks no questions | CORE |
| Project format | UNKNOWN | Open directory bundle, JSON | **Readable in ten years without us** | **DIFFERENTIATOR** |
| Licensing model | **OBSERVED complaint: lifetime converted to subscription** | Undecided, architected model-agnostic | Whatever is sold is never retroactively converted | IMPORTANT |

---

## Where we are deliberately behind

Honesty here is more useful than a matrix of green ticks.

| Gap | Why we accept it |
|---|---|
| No PSD/IDML round-trip in v1 | Large surface, serves a minority workflow, deferrable without architectural cost |
| No RAW support | Would not match the photographer's own conversions; worse than absent |
| No built-in lab catalogue at launch | Ours must be user-authored or permission-granted; a real constraint, honestly borne |
| No collaborative editing | Single-designer assumption; revisit only with evidence |
| Smaller template library at launch | Ours must be original work, and originality takes time |
| Unproven layout quality | The incumbent has years of tuning. This is R3, and it is the risk we most need beta users for |
