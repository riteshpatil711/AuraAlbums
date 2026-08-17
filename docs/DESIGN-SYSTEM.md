# Design System

Original visual language. Owes nothing to any reference product's appearance.

**The governing idea:** the photographs are the only saturated colour on screen.
Everything the application draws is neutral, so that a designer's judgement of
colour, contrast and warmth is made against the image and not against our
chrome. This is not a stylistic preference — a coloured UI adjacent to a
photograph measurably shifts how its colour is perceived, and this application
exists to help people judge photographs.

---

## 1. Colour

Neutral, near-achromatic, with exactly one accent.

```
Surface     canvas-bg      #1B1C1E    the area around the spread
            panel          #232427
            panel-raised   #2A2B2F
            divider        #34363B

Content     text-primary   #E8E9EB
            text-secondary #9BA0A8
            text-disabled  #61666E

Accent      accent         #4C8DFF    selection, focus, active state
            accent-muted   #2E4B7A

Status      error          #FF5C5C
            warning        #F0A83A
            success        #4FBF7B
            info           #6BA8D8

Paper       page-white     #FFFFFF    the album page itself — never tinted
            page-shadow    rgba(0,0,0,0.45)
```

A **light theme** ships with the same structure and inverted surfaces. The album
page is `#FFFFFF` in both. Tinting a page preview is a correctness bug, not a
theme choice.

**Overlay colours** — bleed, trim, safe area, gutter, low-resolution — are drawn
in the accent hue at low opacity with dashed strokes, and are readable over both
light and dark photographs. Every overlay is also distinguishable without colour,
by stroke pattern, for accessibility ([E](E-INTERACTION-SPEC.md) §6).

---

## 2. Typography

UI type is the platform's system face — SF on macOS, Segoe UI Variable on
Windows. A custom UI typeface is an unnecessary download and reads as
un-native.

| Role | Size | Weight | Use |
|---|---|---|---|
| Display | 20 | 600 | Start window headings |
| Title | 16 | 600 | Panel and sheet headings |
| Body | 13 | 400 | Default |
| Label | 12 | 500 | Field labels, tabs |
| Caption | 11 | 400 | Secondary information |
| Numeric | 12 | 400 | **Tabular figures**, monospaced digits |

Numeric fields use tabular figures without exception, so a column of
measurements aligns and a value changing from `120.0` to `99.5` does not shift
the layout under the cursor.

---

## 3. Spacing and geometry

4 px base scale: `4 · 8 · 12 · 16 · 24 · 32 · 48`. Nothing between.
Radii: 4 px controls, 6 px panels, 0 px on the canvas — the album page has square
corners because the printed page does.
Borders: 1 px hairlines, device-pixel-aligned so they do not blur on fractional
scale factors.

Minimum hit target 28 × 28 px for pointer input. Dense tool rows may go to 24 px
in height while keeping a 28 px hit area — a professional tool is allowed to be
dense, but not to be hard to hit.

---

## 4. Component inventory

Each specifies default, hover, active, focus, disabled, and error states. A
component without all six is not finished.

**Controls** — button (primary, secondary, ghost, destructive) · icon button ·
toggle · segmented control · checkbox · radio · slider (with numeric field) ·
numeric field (units + arithmetic) · text field · dropdown · combo box ·
colour well · font picker.

**Containers** — panel · collapsible section · dock · sheet · modal · popover ·
tooltip · context menu · toolbar · status bar.

**Data** — virtualized grid (asset browser) · virtualized list (filmstrip,
preflight) · tree (layers, if built) · table (export report) · badge · tag ·
progress bar · progress ring.

**Canvas** — selection handles · rotation handle · crop overlay · snap guide ·
alignment guide · measurement label · overlay legend.

**Feedback** — inline validation · toast · banner · empty state · loading
skeleton · error state.

---

## 5. Iconography

One family, 20 × 20 nominal, 1.5 px stroke, drawn on a 4 px grid, monochrome,
inheriting text colour. Icons carry a text label in every context except toolbars
where the meaning is unambiguous and a tooltip is present. An icon-only interface
is a memory test, and professional tools are used by people who are tired.

---

## 6. Motion

Fast and functional. 120 ms for state changes, 180 ms for panel transitions,
0 ms for anything on the canvas — a selection must feel instantaneous, and
animation on the canvas competes with the photographs.

Easing: standard ease-out for entrances, ease-in for exits. No bounce, no
overshoot, no spring. Respects the OS reduced-motion setting by dropping to 0 ms
throughout.

---

## 7. Writing

- **Name the object.** "Missing: `IMG_4821.jpg`, used on spread 14" — not "an error occurred".
- **Say what happens next.** Every error names its remedy.
- **No exclamation marks. No apologies. No jokes in error states.**
- **Sentence case** for everything, including buttons.
- **Buttons are verbs.** "Export album", not "OK".
- **Photographer's vocabulary**, not ours: spread, gutter, bleed, trim, safe area, flush mount. Never "container", "node" or "asset ID" in user-facing text.

---

## 8. Layout principles

1. **The canvas is the largest element at every window size.** Panels are secondary and collapsible; the canvas never is.
2. **Panels are fixed-width and collapsible**, not freely resizable to arbitrary proportions. Unlimited flexibility produces layouts users cannot recover from.
3. **One inspector**, contextual to selection. No tab archaeology to find a control.
4. **Status is always visible** — preflight state, background work, sync state — in a status bar rather than in a place the user must remember to check.
5. **Modals only for destructive confirmation and export** ([D](D-SCREEN-MAP.md) §Modal policy).
