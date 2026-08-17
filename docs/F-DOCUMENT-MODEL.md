# F — Document Model

All **RECOMMENDED**. Original design.

---

## 1. Principles

1. **Millimetres, always.** Every coordinate, dimension and offset is a `double` in millimetres. Pixels appear only at the moment of rasterization. A document that stores pixels cannot be re-exported at a different DPI or reflowed to a different album size — and both are required capabilities ([C](C-USER-JOURNEYS.md) J4).
2. **Frames never own pixels.** An `ImageFrame` holds an asset reference and a crop expressed in normalized source coordinates. Replacing the asset, re-editing it externally, or changing the frame's aspect are all non-destructive.
3. **One mutation path.** Nothing modifies the document except a `Command`. This single rule is what makes undo, autosave, journalling and collaboration-later all tractable.
4. **The model has no UI dependency.** `core/` links Qt Core only. If a rule needs `QQuickItem` to evaluate, it belongs somewhere else.
5. **Identity is stable and permanent.** Every entity carries a UUIDv7 assigned at creation, never reused, never reassigned. Client proofing comments anchor to these ids, so they must survive reordering, reflow and round-trips.

---

## 2. Entity tree

```
Project
├─ meta            client, event, dates, notes, created, modified
├─ Asset[]         the catalog (see G)
├─ StyleProfile[]  layout opinion
├─ TextStyle[]     paragraph and character styles
├─ Template[]      saved layouts
└─ Album[]
   ├─ spec         AlbumSpec — geometry, from a lab spec or custom
   ├─ Cover        its own geometry: front, spine, back, flaps
   └─ Spread[]     ordered
      ├─ background
      ├─ Page[]    1 for single-page albums, 2 for facing
      └─ Element[] z-ordered; may span pages
```

A `Spread` owns its elements, not the `Page`. Pages exist to define geometry
(trim, safe area, which side of the gutter), because a full-bleed image spanning
both sides is a normal album element and a page-owned model makes it a special
case forever.

---

## 3. Core types

```
Entity            id: Uuid, kind, created, modified
Transform         x, y, w, h        mm, origin = spread top-left
                  rotation          degrees, about the element centre
                  skewX, skewY      reserved, always 0 in v1
Element : Entity  transform, z: int, opacity: 0..1,
                  locked: bool, visible: bool, parentId: Uuid?, name: string?
```

### 3.1 ImageFrame

```
ImageFrame : Element
  assetId      : Uuid
  crop         : NormRect     { x, y, w, h } in 0..1 of the *oriented* source
  fitMode      : Fill | Fit | Manual
  focalPoint   : NormPoint    used when re-solving crop after aspect change
  flipH/flipV  : bool
  imageRotation: 0 | 90 | 180 | 270   in addition to frame rotation
  border       : { width mm, colour, inset mm, cornerRadius mm }
  effectiveDpi : derived, never stored
```

**Why crop is normalized to the source.** If the source is re-exported at a
different resolution, the crop still means the same thing. If the frame changes
aspect during reflow, the crop is re-solved from `focalPoint` and the subject box
rather than being arbitrarily letterboxed. If the asset is replaced, we know
where the designer was looking.

`effectiveDpi` is computed as `crop.w × source.pixelWidth / frame.w_mm × 25.4`
and is what preflight tests. It is never persisted, because a stored derived
value is a stale value.

### 3.2 TextBox

```
TextBox : Element
  content     : rich text, runs of { text, charStyleId?, overrides }
  styleId     : paragraph style
  frameMode   : Fixed | AutoHeight | AutoFit
  insets      : { t, r, b, l } mm
  vAlign      : Top | Middle | Bottom
  columns     : count, gutter mm
  overflow    : derived — reported by preflight, never silently clipped
```

Typographic values are real units: size and leading in points, tracking in
1/1000 em, baseline shift in points. A slider that produces an opaque number is
not a professional control.

### 3.3 Others

```
Shape : Element        shapeType, fill, stroke, cornerRadius
Graphic : Element      assetId (PNG/SVG), preserveAspect
Background             per spread or per page: Colour | Gradient | Image(assetId, crop)
Group : Element        childIds[]; transform composes onto children
Guide                  orientation, position mm, scope: Spread | Album
```

### 3.4 AlbumSpec

```
AlbumSpec
  pageW, pageH        mm, trim size of a single page
  facing              bool
  bleed               { t, r, b, l } mm
  safeArea            { t, r, b, l } mm
  gutterWidth         mm — the band across the spine to keep subjects out of
  spineWidth          mm or a formula over page count and paper weight
  pageCountRule       { min, max, increment }
  coverSpec           wrap, flaps, spine, deboss area
  colourProfile       ICC name
  exportDefaults      format, dpi, bleed inclusion, naming template
  labId, labSpecVersion
```

---

## 4. Derived values

Never persisted, always computed: effective DPI, text overflow, bounding boxes,
preflight results, snap targets, spine width where formula-driven, page numbers.

**Rule:** if it can be computed from the document, it is not in the document.
Every persisted derived value is a future bug where the cache and the truth
disagree, and the user believes the cache.

---

## 5. Command and history

### 5.1 Shape

```
Command
  id, timestamp
  apply(doc)     : mutate, return an inverse
  revert(doc)
  mergeKey       : string? — commands with the same key, adjacent in time
                   and within the merge window, collapse into one
  label          : user-facing, appears in the history list
  affectedIds    : Uuid[] — drives selective invalidation of caches
```

Composite commands hold children and apply/revert them in order. Auto-build,
template application, reflow and multi-select delete are all composites — one
undo step each ([E](E-INTERACTION-SPEC.md) §5).

### 5.2 Stack

Linear undo/redo. **No branching history in v1** — it is a large amount of UI for
a case professional users rarely ask for, and it can be added later without
changing the command shape.

Depth is bounded by memory, not by count: commands are retained until the stack
exceeds a byte budget, then trimmed from the oldest. A drag of a 200 MB image
does not evict 400 cheap commands, because commands store *deltas*, not content.

### 5.3 The invariant that matters

**Every mutation goes through the stack.** Not "most". The moment one code path
mutates the document directly, undo becomes unreliable in a way that is nearly
impossible to debug later, and users stop trusting it — at which point they start
saving copies manually, and the product has failed at its core promise.

Enforcement: the document exposes no public mutators. `apply` receives a
`MutationToken` that only the command dispatcher can construct. This is checked
by the compiler, not by discipline.

---

## 6. Validation

Structural invariants, asserted on load and after every command in debug builds:

- No orphaned elements; every `parentId` resolves.
- No cycles in group parentage.
- Every `assetId` resolves to a catalog row (which may be `offline`).
- Z-order is a total order within a spread.
- Element geometry is finite; no NaN, no infinities.
- Spread count satisfies the album spec's page-count rule, or is explicitly flagged.
- Crop rects lie within 0..1 and have positive area.

Load-time repair is permitted for recoverable violations, and every repair is
logged and surfaced. Silent repair is not permitted — a file that changed on
open, without saying so, is how trust in a format dies.

---

## 7. Versioning

`schemaVersion` on the document. Migrations are forward-only, each one a pure
function from version *n* to *n+1*, each independently tested against archived
fixture documents. A file written by a newer version opens read-only in an older
one with a clear explanation rather than a parse failure.
