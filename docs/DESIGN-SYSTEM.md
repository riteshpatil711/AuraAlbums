# Design System

**Derived from Auralense.** AuraAlbums and Auralense are one product family and
must look like it. The source of truth is `auralense/design_guidelines.json` —
read it, do not work from this summary alone, and do not re-derive tokens that
already exist there.

**The governing tension:** Auralense's language is dark, jewel-toned and
high-contrast, which suits a marketing site and a CRM. AuraAlbums is a tool for
*judging photographs*, and a coloured or high-contrast UI adjacent to an image
measurably shifts how that image's colour and tone are perceived. So the rule is:

> **Chrome matches Auralense exactly. The canvas region does not compete with the
> photographs.**

Everything outside the canvas — panels, toolbars, dialogs, start window,
preferences — uses Auralense tokens unmodified. The canvas surround and the
album page are governed by §1.2 below, and that is a functional requirement,
not a style preference.

---

## 1. Colour

### 1.1 Chrome — Auralense tokens, unmodified

```
Background   base           #0A0A0C
             surface        #141417
             surface_hover  #1C1C20

Text         primary        #FFFFFF
             secondary      #A1A1AA
             muted          #71717A

Border       default        rgba(255,255,255,0.05)
             hover          rgba(255,255,255,0.15)
             focus          rgba(255,255,255,0.30)

Accent       primary        #FFFFFF
             primary_hover  #E4E4E7
             success        #10B981
```

Auralense surface treatments carry over: glass panels
(`backdrop-blur` over `black/40` with a `white/10` border), flat cards on
`#141417` with `white/5` borders that brighten on hover, 2xl radii on cards,
full radii on buttons, xl on inputs.

Status colours beyond `success` are not defined in the Auralense file. **RECOMMENDED**
additions, to be confirmed against Auralense before use so both products stay
consistent: `error #F87171`, `warning #FBBF24`, `info #60A5FA`.

### 1.2 Canvas region — the deliberate exception

```
canvas-surround   #0A0A0C   Auralense base, unmodified
page-white        #FFFFFF   the album page. NEVER tinted, in any theme
page-shadow       rgba(0,0,0,0.55)
```

**Selection and canvas affordances may not use `accent.primary` (`#FFFFFF`).**
White selection handles, snap guides and crop overlays are invisible against a
white album page and against high-key photographs, which is most wedding work.
Canvas affordances use a distinct hue with a contrasting outline so they read
over any image:

```
selection    #4C8DFF  with a 1px rgba(0,0,0,0.6) outline
snap-guide   #10B981  Auralense success — already in the family
overlay      bleed / trim / safe area / gutter: accent hue, low opacity,
                      dashed, each distinguishable by stroke pattern alone
```

This is the one place AuraAlbums diverges from Auralense, it is divergence for a
functional reason, and it is recorded here so nobody "fixes" it later.

A **light theme** ships with inverted chrome surfaces. `page-white` is `#FFFFFF`
in both. Tinting a page preview is a correctness bug, not a theme choice.

---

## 2. Typography

**Auralense faces, adapted to desktop density.** Headings in **Cabinet Grotesk**
(light / bold / black), body in **Manrope** (regular / medium / semibold),
matching `design_guidelines.json`.

**Before bundling either font, verify its licence permits redistribution inside a
commercial desktop application** — web-font usage on Auralense does not by itself
grant desktop embedding rights. This is a check to perform, not an assumption to
carry. If either licence does not permit it, fall back to the platform system
face for that role and record the deviation.

Auralense's web hierarchy (`text-4xl` headings, `py-20` sections) is built for
marketing pages and is far too loose for a tool where the canvas must dominate.
Desktop scale:

| Role | Face | Size | Weight | Use |
|---|---|---|---|---|
| Display | Cabinet Grotesk | 20 | Light | Start window headings |
| Title | Cabinet Grotesk | 15 | Medium | Panel and sheet headings |
| Overline | Manrope | 10 | Bold, `0.2em` tracking, uppercase | Section labels — an Auralense signature worth keeping |
| Body | Manrope | 13 | Regular | Default |
| Label | Manrope | 12 | Medium | Field labels, tabs |
| Caption | Manrope | 11 | Regular | Secondary information |
| Numeric | Manrope | 12 | Regular, **tabular figures** | All measurements |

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
