# B — Feature Inventory

Priority classes: **CORE** (product is meaningless without it) · **IMPORTANT**
(product is unprofessional without it) · **OPTIONAL** (earns its place later) ·
**FUTURE** (post-v1) · **DIFFERENTIATOR** (why someone switches to us).

Sub-project column maps to [O-ROADMAP](O-ROADMAP.md).

---

## 1. Project management

| Feature | Class | Sub-project | Notes |
|---|---|---|---|
| Create / open / recent projects | CORE | P0 | |
| Duplicate project (with or without assets) | IMPORTANT | P0 | Second album from one shoot |
| Rename, archive, delete | IMPORTANT | P0 | Delete never touches originals |
| Project metadata: client, event, date, notes | CORE | P0 | |
| Multiple albums per project | IMPORTANT | P0 | Parent album + two parent copies is the common sale |
| Derive album from album at a different size | DIFFERENTIATOR | P4 | Reflow 12×36 → 8×24 keeping design intent; see [I](I-LAYOUT-ENGINE.md) §7 |
| Project templates / house style | IMPORTANT | P4 | Studio ships its own defaults |
| Open project from start window | IMPORTANT | P10 | **OBSERVED** as a reference-product change worth matching |

## 2. Album configuration

| Feature | Class | Sub-project | Notes |
|---|---|---|---|
| Album size: any width × height, mm or inch | CORE | P3 | Stored in mm |
| Page count, min/max, increment rules | CORE | P3 | Labs sell in increments of 2 or 4 |
| Spread model: single page, facing pages, flush-mount | CORE | P3 | |
| Bleed, trim, safe area, gutter, spine width | CORE | P3 | Independent per edge |
| Cover: type, wrap, spine, flaps, debossing area | IMPORTANT | P3 | Cover is a different geometry from an interior spread |
| Lab specification presets | CORE | P3 | Data file, not code — [J](J-API-ARCHITECTURE.md) §3 |
| Custom lab spec authoring + share/import | DIFFERENTIATOR | P3 | Nobody lets photographers author these cleanly |
| Change album size mid-project with reflow | DIFFERENTIATOR | P4 | Requires mm-based geometry throughout |
| Page numbering with rules and exclusions | OPTIONAL | P7 | |

## 3. Asset management

| Feature | Class | Sub-project | Notes |
|---|---|---|---|
| Import folder / drag-drop / recursive | CORE | P1 | |
| Link-in-place, never copy originals | CORE | P1 | Copying 80 GB per project is unacceptable |
| Derivative pyramid: thumb / proxy / print | CORE | P1 | [L](L-PERFORMANCE-ARCHITECTURE.md) §3 |
| EXIF: capture time, orientation, camera, lens | CORE | P1 | Capture time drives sequencing |
| Filters: all / used / unused / missing | CORE | P1 | **OBSERVED** as the reference set; we add *low-resolution* and *flagged* |
| Sort: capture time, filename, rating, quality | IMPORTANT | P1 | |
| Search by filename and metadata | IMPORTANT | P1 | |
| Ratings, colour labels, favourites | IMPORTANT | P1 | Read Lightroom XMP sidecars where present |
| External-edit detection and auto-refresh | IMPORTANT | P1 | **OBSERVED** behaviour worth matching exactly |
| Relink single / relink folder / relink by name | CORE | P1 | Missing files are routine, not exceptional |
| Offline assets: work from proxies without originals | DIFFERENTIATOR | P1 | Design on a laptop with the drive at home |
| Duplicate detection (perceptual) | IMPORTANT | P8 | |
| Consolidate / collect assets to one folder | OPTIONAL | P1 | For archiving |

## 4. Canvas and spread engine

| Feature | Class | Sub-project | Notes |
|---|---|---|---|
| Spread view, page view, multi-spread grid | CORE | P2 | |
| Zoom, pan, fit-to-screen, 100%, zoom-to-selection | CORE | P2 | |
| Rulers, guides, grid, custom guides | IMPORTANT | P2 | |
| Snapping: guides, edges, centres, other elements, gutter | CORE | P2 | With a modifier to suspend |
| Overlays: bleed, trim, safe area, gutter, low-res warning | CORE | P2 | Toggleable, printed never |
| Selection: single, marquee, additive, select-all-of-type | CORE | P2 | |
| Transform: move, resize, rotate, with numeric entry | CORE | P2 | Numeric entry is not optional |
| Keyboard nudge, coarse and fine | CORE | P2 | |
| Group / ungroup, lock / unlock, show / hide | IMPORTANT | P2 | |
| Z-order: forward, backward, front, back | IMPORTANT | P2 | |
| Align 6 ways, distribute 2 ways, equal spacing | IMPORTANT | P2 | |
| Copy / paste / paste-in-place / duplicate | CORE | P2 | |
| Spread operations: add, delete, duplicate, reorder | CORE | P2 | |
| Layers panel | OPTIONAL | P2 | Album spreads are shallow; a z-list may suffice |

## 5. Image frames

| Feature | Class | Sub-project | Notes |
|---|---|---|---|
| Frame with independent crop, fit and fill | CORE | P2 | Crop stored normalized to source |
| Focal-point positioning | CORE | P2 | |
| Pan and zoom image within frame | CORE | P2 | |
| Rotate and flip image within frame | IMPORTANT | P2 | |
| Replace image, keep frame | CORE | P2 | The single most-used revision operation |
| Swap two images between frames | IMPORTANT | P2 | |
| Frame borders, insets, corner radius | IMPORTANT | P2 | |
| Drop shadow | OPTIONAL | P7 | |
| Non-rectangular masks | OPTIONAL | P7 | |
| Full-bleed and spread-spanning frames | CORE | P2 | Must handle the gutter correctly |
| Subject-aware crop | DIFFERENTIATOR | P8 | [K](K-AI-ARCHITECTURE.md) |
| Gutter-safety check on faces | DIFFERENTIATOR | P6 | Nobody does this well |

## 6. Layout and templates

| Feature | Class | Sub-project | Notes |
|---|---|---|---|
| Auto-build whole album from a selection | CORE | P4 | |
| Per-page layout cycling, left and right independent | CORE | P4 | **INFERRED** as the correct core loop |
| Candidate alternatives shown, not just applied | DIFFERENTIATOR | P4 | Cycling blind is the current norm |
| Template grammar generation | CORE | P4 | [I](I-LAYOUT-ENGINE.md) |
| Style profiles: density, symmetry, margins | DIFFERENTIATOR | P4 | Replaces the market opinion we gave up |
| Save / name / categorise / favourite templates | IMPORTANT | P4 | |
| Apply template preserving image order | IMPORTANT | P4 | |
| Lock a spread against auto-changes | IMPORTANT | P4 | |
| Sequencing by capture time | IMPORTANT | P4 | |
| Event/scene grouping | DIFFERENTIATOR | P8 | Ceremony, portraits, reception |
| Repetition avoidance across adjacent spreads | DIFFERENTIATOR | P4 | Scoring penalty, cheap and highly visible |

## 7. Typography

Deliberately over-invested, because thin text tooling is an **OBSERVED**
complaint about the category.

| Feature | Class | Sub-project | Notes |
|---|---|---|---|
| Text box, point and area | CORE | P7 | |
| Family, size, weight, style, case | CORE | P7 | |
| Tracking, leading, baseline shift, kerning mode | IMPORTANT | P7 | Real units, not slider values |
| Alignment, justification, indents, space before/after | IMPORTANT | P7 | |
| Colour, opacity, stroke | IMPORTANT | P7 | |
| OpenType features: ligatures, alternates, oldstyle figures | DIFFERENTIATOR | P7 | Wedding typography lives on these |
| Paragraph and character styles | DIFFERENTIATOR | P7 | Consistency across 60 spreads |
| Overflow detection and reporting | IMPORTANT | P6 | Preflight, not a silent clip |
| Font embedding and missing-font handling | CORE | P7 | Reopening must not silently substitute |
| Vertical text, RTL | FUTURE | — | |

## 8. Backgrounds and graphics

| Feature | Class | Sub-project | Notes |
|---|---|---|---|
| Solid colour background per page/spread | CORE | P2 | |
| Gradient background | OPTIONAL | P7 | |
| Image background, full bleed | IMPORTANT | P2 | |
| Imported graphics: PNG, SVG | IMPORTANT | P7 | Studio logos, monograms |
| Shapes: rect, ellipse, line | OPTIONAL | P7 | |

## 9. Preflight and quality control

**DIFFERENTIATOR as a whole.** See [N](N-TESTING-STRATEGY.md) for verification.

| Check | Class | Sub-project |
|---|---|---|
| Effective resolution below threshold at print size | CORE | P6 |
| Element crosses trim without reaching bleed | CORE | P6 |
| Content inside safe area violated | CORE | P6 |
| Face or subject inside the gutter band | DIFFERENTIATOR | P6 |
| Face cropped at a frame edge | DIFFERENTIATOR | P6 |
| Text overflow or clipped text | CORE | P6 |
| Missing or offline asset | CORE | P6 |
| Missing font | CORE | P6 |
| Non-uniform image scaling (stretch) | IMPORTANT | P6 |
| Same image used twice in the album | IMPORTANT | P6 |
| Near-duplicate images on facing pages | IMPORTANT | P8 |
| Inconsistent margins across spreads | OPTIONAL | P6 |
| Page count not valid for the lab spec | CORE | P6 |
| Colour profile mismatch with export preset | IMPORTANT | P6 |
| Empty frame left in the design | CORE | P6 |

Each check reports: severity, the element it concerns, a plain-language
explanation, and — where possible — a one-click fix. A check that cannot explain
itself is not shipped.

## 10. Export

| Feature | Class | Sub-project | Notes |
|---|---|---|---|
| JPEG, quality and chroma controlled | CORE | P5 | |
| TIFF, 8/16-bit, uncompressed or LZW | IMPORTANT | P5 | Many labs prefer TIFF |
| PDF and PDF/X-3 | CORE | P5 | **OBSERVED** X-3 as the category norm; independently correct |
| PDF/X-1a for pre-separated CMYK labs | IMPORTANT | P5 | |
| PNG | OPTIONAL | P5 | |
| Spread export and single-page export | CORE | P5 | |
| Cover export as its own geometry | CORE | P5 | |
| Selectable DPI with effective-resolution feedback | CORE | P5 | |
| Bleed included / excluded | CORE | P5 | |
| ICC profile embedding and conversion | CORE | P5 | LittleCMS |
| File naming templates with tokens | IMPORTANT | P5 | Labs reject wrong names |
| Export presets, per lab | CORE | P5 | |
| Low-resolution proof export | IMPORTANT | P5 | |
| Resumable and parallel export | IMPORTANT | P5 | Multiple `aura-render` instances |
| Export report with preflight results | DIFFERENTIATOR | P6 | Proof that the file is correct |
| PSD / IDML round-trip | FUTURE | — | **OBSERVED** in the reference product; not v1 |

## 11. Proofing

| Feature | Class | Sub-project | Notes |
|---|---|---|---|
| Publish album to Auralense | DIFFERENTIATOR | P9 | Structured, not flat |
| Client comments addressed to elements | DIFFERENTIATOR | P9 | Not "page 12 looks off" |
| Revision rounds with status | IMPORTANT | P9 | |
| Approval capture and lock | IMPORTANT | P9 | |
| Version history and compare | IMPORTANT | P9 | |
| Offline proof PDF as a fallback | CORE | P5 | Works with no account |

## 12. System, shell and workflow

| Feature | Class | Sub-project | Notes |
|---|---|---|---|
| Undo / redo across every operation | CORE | P0 | Command stack — [F](F-DOCUMENT-MODEL.md) §5 |
| Autosave and crash recovery | CORE | P0 | |
| Project versioning and snapshots | IMPORTANT | P0 | |
| Full-screen presentation preview | IMPORTANT | P2 | Show the couple |
| Customisable keyboard shortcuts | DIFFERENTIATOR | P2 | **INFERRED** thin coverage in the category |
| Command palette | DIFFERENTIATOR | P2 | Every action, searchable |
| Preferences, units, colour settings | IMPORTANT | P10 | |
| Update channel and release notes | IMPORTANT | P10 | Sparkle / WinSparkle |
| Entitlement check, decoupled | IMPORTANT | P10 | [M](M-SECURITY-MODEL.md) §4 |
| Crash reporting, opt-in | IMPORTANT | P10 | |
| Onboarding and sample project | IMPORTANT | P10 | |
| Localisation scaffolding | OPTIONAL | P10 | Strings externalised from day one |
