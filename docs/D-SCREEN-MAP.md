# D — Screen Map

Three top-level surfaces. A professional tool should not have more.

```
Start window ──▶ Editor ──▶ Export dialogue
                   │
                   ├── Album setup (sheet)
                   ├── Preflight (dock)
                   ├── Proofing (dock)
                   └── Preferences (window)
```

---

## 1. Start window

Not a splash screen — a working surface.

- Recent projects with thumbnail, client, album spec, last modified, sync state.
- New project, open, open sample.
- Search across recent projects.
- Restore-after-crash entry when applicable.
- Release notes and update state, unobtrusive.

**States:** empty (first run, shows the sample project prominently) · populated ·
searching · restoring.

## 2. Editor

One window, four regions. The canvas is the largest thing on screen at every
window size; panels yield to it.

```
┌──────────────────────────────────────────────────────────────┐
│ Toolbar: mode · zoom · overlays · preflight state · publish  │
├──────────┬─────────────────────────────────────┬─────────────┤
│ Browser  │              CANVAS                 │  Inspector  │
│ (assets) │   spread / page / grid views        │ (contextual)│
│          │                                     │             │
├──────────┴─────────────────────────────────────┴─────────────┤
│ Spread filmstrip: reorder · add · duplicate · lock · status  │
└──────────────────────────────────────────────────────────────┘
```

### 2.1 Asset browser (left)

- Thumbnail grid, virtualized, size-adjustable.
- Filter bar: **all · used · unused · missing · low-resolution · flagged**.
  The first four are **OBSERVED** as the reference set; the last two are ours.
- Sort: capture time, filename, rating, quality score.
- Search field.
- Per-thumbnail badges: use count, rating, offline, low-resolution, duplicate-group.
- Multi-select with range and additive modifiers; drag to canvas.

**States:** empty · ingesting (progressive fill with a subtle per-tile placeholder) · filtered-empty (explains which filter is hiding things) · all-offline.

### 2.2 Canvas (centre)

Views: **spread** (default) · **single page** · **spread grid** (overview and reorder) · **presentation** (full screen, no chrome).

Persistent affordances: rulers, guides, overlay toggles for bleed / trim / safe
area / gutter / low-resolution, selection handles, alignment feedback, snap
indicators.

**States:** empty album · spread selected · element(s) selected · text editing ·
crop editing · layout-candidate cycling · locked spread · rendering placeholder
(proxy not yet available).

### 2.3 Inspector (right)

Contextual, one panel, no tab archaeology:

| Selection | Panel content |
|---|---|
| Nothing | Spread properties: background, layout, lock, notes |
| Image frame | Position/size (numeric, mm), rotation, crop, fit mode, focal point, border, source asset, effective DPI |
| Text box | Full typography controls, style assignment, overflow state |
| Multiple | Align, distribute, common transform fields, batch operations |
| Shape/graphic | Geometry, fill, stroke |

Every numeric field accepts typed values with units and arithmetic (`120mm`,
`4.75in`, `= 120/2`).

### 2.4 Spread filmstrip (bottom)

Horizontal, virtualized, drag to reorder. Per-spread badges: preflight severity,
lock state, comment count, approval state. Context menu: duplicate, delete,
insert before/after, lock, reset layout.

## 3. Album setup (sheet over editor)

Lab and preset picker; size, orientation, page count with validity rules; bleed,
trim, safe area, gutter, spine; cover configuration; colour profile; units.
Live geometry preview showing exactly what will be trimmed. Changing an album
spec mid-project shows an explicit impact summary before committing.

## 4. Preflight (dock)

Grouped by severity: **error** (blocks export) · **warning** (export allowed,
acknowledged) · **note**. Each row: plain-language description, affected element,
jump-to action, and a one-click fix where one exists. A filter to show only the
current spread. A summary state in the toolbar that is always visible, so
preflight is never something the user forgets to run.

## 5. Proofing (dock)

Publish controls, round history, comment list anchored to elements, resolve/reply
actions, approval state. Degrades gracefully to "not connected" with the offline
proof PDF still available.

## 6. Export dialogue

Preset picker; format, DPI, colour, bleed, naming template with live preview of
resulting filenames; destination; scope (whole album / range / current spread /
cover only); estimated size and time. Progress is per-spread and cancellable.
Completion shows an export report including the preflight state at export time.

## 7. Preferences (separate window)

Units · colour management and monitor profile · cache location and size limits ·
keyboard shortcuts (searchable, rebindable, exportable) · performance (worker
counts, GPU backend) · updates · privacy and crash reporting · account and
entitlement.

---

## Cross-cutting states

Every surface specifies these; none are left to improvisation:

**Empty** — explains what goes here and offers the action that fills it.
**Loading** — progressive where possible, never a blocking modal.
**Error** — states what happened, what it affects, and the next action.
**Offline** — degraded but working; names precisely what is unavailable.
**Busy** — background work is visible and cancellable, never silent.

## Modal policy

**RECOMMENDED, and enforced in review:** modal dialogues are permitted only for
destructive confirmations and export. Everything else is a sheet, a dock or an
inline affordance. Every modal is dismissible from the keyboard. Rationale —
modal interruption is the dominant complaint pattern in creative tools, and the
cheapest time to prevent it is before any of it is built.
