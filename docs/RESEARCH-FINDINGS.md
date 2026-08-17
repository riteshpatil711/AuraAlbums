# Black-Box Research Findings

Method: public product pages, public help documentation, public release notes,
public user reviews, and public print-lab specifications. Normal reading of
publicly served pages only. No authentication was bypassed, no licensing or
paywall circumvented, no private API accessed, no source code or proprietary
asset obtained or reproduced.

---

## 1. Reference product — capability evidence

### 1.1 Export

**OBSERVED.** Export formats are JPG, PDF, PDF/X-3, PSD (Photoshop) and IDML
(InDesign). [Source](https://help.smartalbums.com/article/804-export-formats)

**OBSERVED.** The export documentation page states formats only. DPI options,
colour-profile handling, bleed treatment, page-vs-spread output and file-naming
rules are **not documented publicly**.

**INFERRED.** The choice of **PDF/X-3** rather than X-1a or X-4 is significant.
X-1a permits only CMYK, greyscale and spot colour, forcing conversion before
export. X-4 preserves live transparency and layers. X-3 sits between: it accepts
ICC-tagged device-independent colour, so RGB image data survives and the lab
performs its own conversion with its own output profile. For photographic album
work — where the source is sRGB or AdobeRGB and every lab has a different press
profile — that is the technically correct middle. We reach the same conclusion
independently in [H-RENDERING-ARCHITECTURE](H-RENDERING-ARCHITECTURE.md).

**UNKNOWN.** Export DPI options, naming templates, spread-vs-page selection.

### 1.2 Keyboard model

**OBSERVED.** The full documented shortcut set:
[Source](https://help.smartalbums.com/article/794-keyboard-shortcuts)

| Function | Mac | Windows |
|---|---|---|
| Show/hide Image Browser | ⌘⌥1 | Ctrl+Alt+1 |
| Show/hide Image Inspector | ⌘⌥2 | Ctrl+Alt+2 |
| Show/hide Timeline | ⌘⌥3 | Ctrl+Alt+3 |
| Cycle template, **left** page next/prev | A / Q | A / Q |
| Cycle template, **right** page next/prev | S / W | S / W |
| Copy tone adjustments | ⌘⇧C | Ctrl+Shift+C |
| Paste tone adjustments | ⌘⇧V | Ctrl+Shift+V |
| Filter: all images | ⌘⌃A | Ctrl+Ctrl+A |
| Filter: used images | ⌘⌃U | Ctrl+Ctrl+U |
| Filter: unused images | ⌘⌃N | Ctrl+Ctrl+N |
| Filter: missing images | ⌘⌃M | Ctrl+Ctrl+M |

**INFERRED — the single most important finding in this research.** Separate
left-page and right-page cycling keys mean the **page, not the spread, is the
layout unit**, and that the core design loop is *fix the photo set for a page,
then cycle candidate layouts*. Cycling must therefore be an index lookup into a
precomputed candidate array — layouts cannot be generated per keystroke and still
feel instant. This directly shapes [I-LAYOUT-ENGINE](I-LAYOUT-ENGINE.md).

**INFERRED.** A dedicated "missing images" filter implies assets are linked by
path rather than copied into the project, and that relinking is a first-class,
frequently-used workflow rather than an error path.

**INFERRED.** Twelve documented shortcuts is a thin keyboard surface for a
professional tool. No documented shortcuts for nudge, align, distribute, group,
lock, z-order, zoom-to-fit, spread navigation, or undo granularity. This is an
opportunity, recorded in [COMPETITIVE-MATRIX](COMPETITIVE-MATRIX.md).

### 1.3 Editing scope

**OBSERVED.** The product offers "very minor image editing features" — tone
adjustments — and explicitly defers detailed editing to Lightroom and Photoshop
on the stated grounds that "every photographer's editing style varies greatly."
[Source](https://help.smartalbums.com/article/800-smartalbums-image-editing-features)

**OBSERVED.** When a source image is edited externally, the change is detected
and the file auto-updates.

**RECOMMENDED.** Adopt the same scope boundary. An album designer that grows into
a photo editor competes with Lightroom and loses. A filesystem watcher on linked
originals is table stakes, not a differentiator.

### 1.4 Layout, templates, proofing

**OBSERVED.** Automatic album creation described as using "complex algorithms and
image metadata"; a Timeline feature; double-click a spread to edit its layout;
adjustable photo focus points, opacity, borders and colour tones; text, frames,
backgrounds and patterns; user-saved custom template libraries; a dedicated cover
design function; cloud proofing with client feedback collected in-product; 170+
built-in print-lab specifications; PSD/IDML round-trip to Adobe applications.
[Source](https://www.smartalbums.com/smartalbums/)

**OBSERVED.** Public documentation totals 244 articles across 27 categories.
Largest categories: How-to (41), Release Notes (40), Troubleshooting (24),
General (20), Cloud Proofing (18), Printing & Lab Specs (11).
[Source](https://help.smartalbums.com/)

**INFERRED.** Troubleshooting being the third-largest category, and Printing &
Lab Specs warranting eleven articles, indicates that print-spec correctness is a
persistent support burden in this product category. Preflight is therefore not a
nice-to-have; it is support-cost reduction. See [B](B-FEATURE-INVENTORY.md) and
[N-TESTING-STRATEGY](N-TESTING-STRATEGY.md).

**UNKNOWN.** The layout algorithm, its scoring criteria, its template geometry,
and the contents of the template library. We did not attempt to determine these
and have designed our own from first principles.

### 1.5 Technology stack

**OBSERVED, verbatim.** Release 2025.6.0: *"Mac Qt6 upgrade: We've released an
updated version of the SmartAlbums application for Mac machines."* The same
release adds *"native support for ARM-based Mac machines (Apple Silicon), making
SmartAlbums significantly faster with lower energy consumption"* and fixes
*"multiple minor bugs related to the Qt6 framework upgrade."*
[Source](https://help.smartalbums.com/article/1181-smartalbums-2025-6-0)

**OBSERVED.** Release 2025.3.1 shipped a framework update "for Windows machines
only" with the note that "the same upgrades will be released for Mac soon." That
page does **not** itself name Qt.
[Source](https://help.smartalbums.com/article/1179-smartalbums-2025-3-1)

**INFERRED.** The reference product runs on Qt 6, migrated Windows-first in early
2025 and macOS in mid-2025. This is corroborating evidence that Qt sustains this
exact workload commercially — a material input to our own framework choice.

**OBSERVED.** Native Apple Silicon support arrived in mid-2025 — roughly five
years after the first M1 Macs — meaning the product ran under translation on a
Mac-majority profession for an extended period. Recorded as a competitive
opening: we ship ARM-native on day one.

**OBSERVED.** Published minimum system requirements are modest: multi-core CPU,
1024×768 display, OpenGL 2.1, 4 GB RAM, 200 MB disk.

### 1.6 Public criticism

**OBSERVED**, from published reviews:

| Complaint | Our response |
|---|---|
| Sluggish on large projects and high-resolution images | Performance budget as a CI acceptance gate — [L](L-PERFORMANCE-ARCHITECTURE.md) |
| Very limited text formatting | Real typography engine — [B](B-FEATURE-INVENTORY.md) §7 |
| Poor image preview fidelity | Proxy resolution and resampling quality specified — [H](H-RENDERING-ARCHITECTURE.md) |
| Lifetime licences later converted to subscription, described by users as dishonest | Entitlement decoupled from the product; no model committed. Whatever is chosen must never be retroactively converted — [M](M-SECURITY-MODEL.md) |

Sources: [Capterra reviews](https://www.capterra.com/p/188373/SmartAlbums/reviews/),
[Shotkit review](https://shotkit.com/smart-albums-review/).

### 1.7 Adjacent products

**OBSERVED.** Fundy Designer markets "AutoFlow" automatic layout generation and a
library of 40+ album templates plus importable design elements, on macOS and
Windows, with print-lab integration.
[Source](https://www.fundydesigner.com/features/)

**OBSERVED.** InDesign and Affinity Publisher are the fallback for photographers
needing master pages, custom grids and precise typography — the capability
album-specific tools are commonly said to lack.

---

## 2. Print-domain research

**OBSERVED.** A *spread* is two sides — left and right pages — with the *gutter*
between them. Labs sometimes say "sides" rather than "pages".
[Source](https://redtreealbums.helpscoutdocs.com/article/60-trim-gutter-and-file-size)

**OBSERVED.** Flush-mount means the print is mounted across the gutter and
extends to all edges of the spread, allowing a single image to span both sides.
[Source](https://www.zno.com/flush-mount.html)

**OBSERVED.** Common bleed default is 0.125 in / 3 mm per side, but the printer's
own specification always takes precedence. A standard safe area is 0.25 in from
each edge. For album work, the outermost ~0.25 in of a full-bleed image may be
trimmed; non-bleed content is commonly kept 0.75–1 in from the edge. 300 DPI is
the working resolution.
[Source](https://redmondimaging.com/demystifying-print-specifications-a-breakdown-of-bleed-trim-and-safe-area/)

**OBSERVED.** PDF/X-1a: CMYK, greyscale and spot only; transparency flattened.
PDF/X-3: accepts ICC-tagged device-independent colour. PDF/X-4: live
transparency, layers, and CMYK/RGB/Lab/spot.
[Source](https://pdfa.org/technical-side-and-requirements-of-pdfx/)

**RECOMMENDED.** Default to **PDF/X-3 with ICC-tagged RGB**, offer X-1a for labs
that demand pre-separated CMYK, and treat X-4 as out of scope for v1 because we
emit no live transparency.

---

## 3. Framework research

**OBSERVED.** From Qt 6.0 onward the Qt Quick default adaptation renders through
the **Rendering Hardware Interface (RHI)**, which records draw commands and
translates them to OpenGL, Vulkan, Metal or Direct3D — Direct3D 12 on Windows 10
1703+, Metal 1.2+, Vulkan 1.0+.
[Source](https://doc.qt.io/qt-6/qtquick-visualcanvas-scenegraph.html),
[QRhi](https://doc.qt.io/qt-6/qrhi.html)

**OBSERVED.** `QQuickPaintedItem` renders via an indirect 2D surface — software
rasterization or an FBO — making it a **two-step operation**.
**RECOMMENDED.** Do not use it for the canvas. Use custom scene-graph nodes.

**OBSERVED.** `QColorSpace` supports **RGB or Gray ICC profiles only**.
[Source](https://doc.qt.io/qt-6/qcolorspace.html)

**OBSERVED.** Since Qt 6.8, `QPdfWriter` supports RGB, CMYK, Grayscale and Auto
colour modes, CMYK pens and fills, and ICC output intent via `QPdfOutputIntent`.
Qt embeds an ICC profile for PDF/A-1b output.
[Source](https://doc.qt.io/qt-6.8/whatsnew68.html)

**INFERRED.** Because `QColorSpace` handles no CMYK profiles, a genuinely
colour-managed CMYK path still requires LittleCMS. Qt alone is insufficient.

**OBSERVED — licensing.** Qt is offered under commercial, LGPLv3 and GPL terms.
Under LGPLv3, dynamic linking permits keeping application source proprietary;
static linking may subject the application itself to the LGPL. Obligations
include delivering the complete corresponding source of the Qt libraries used
*even if unmodified*, and allowing the user to relink — including reverse
engineering for that purpose — with sufficient installation information.
Fourteen Qt modules are unavailable under LGPL, among them **Qt Qml Compiler**,
Qt Quick 3D and Qt Graphs.
[Source](https://www.qt.io/development/open-source-lgpl-obligations),
[Qt licensing](https://doc.qt.io/qt-6/licensing.html)

**OBSERVED.** A small-business tier exists, gated at **≤ €1M annual revenue**,
maximum three licences per company, five support tickets per year.
[Source](https://www.qt.io/development/qt-for-small-business)
**UNKNOWN.** Qt does not publish list prices for standard commercial tiers;
pricing is quote-based. Secondary sources cite figures we could not verify and
that are therefore not relied upon.

**Consequence, RECOMMENDED.** Build LGPLv3-compliant from the first commit:
dynamic linking only, no static Qt, no GPL-only modules — which means **no QML
ahead-of-time compilation**. This keeps a commercial licence optional rather than
forced. Tracked in [P-RISK-REGISTER](P-RISK-REGISTER.md).

---

## 4. What we deliberately did not determine

- Any reference product's layout algorithm, scoring function or template geometry.
- Any reference product's project file format or internal data model.
- Any reference product's lab-specification database contents.
- Any reference product's source code, binaries, or protected assets.

All corresponding AuraAlbums designs are original and marked **RECOMMENDED**.
