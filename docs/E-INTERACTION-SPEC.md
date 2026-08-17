# E — Interaction Specification

---

## 1. Direct manipulation

### 1.1 Placing images

| Gesture | Result |
|---|---|
| Drag image onto an **empty frame** | Fills; crop solved subject-aware; frame geometry unchanged |
| Drag image onto an **occupied frame** | Replaces; previous image returns to unused; crop re-solved |
| Drag image onto **empty canvas** | Creates a frame at a layout-appropriate size and position |
| Drag **multiple** images onto a spread | Regenerates the spread layout for that photo count |
| Drag a frame **onto another frame** | Swaps their images, each crop re-solved for its new aspect |
| Double-click a frame | Enters crop mode |

Every one of these is undoable as a single command.

### 1.2 Crop mode

Image moves inside a fixed frame. Scroll or pinch zooms about the cursor. Drag
pans, constrained so the frame can never expose empty space. Modifiers: constrain
to axis; reset to fill. A subject overlay shows detected faces so the designer
can see what they are about to cut. Escape commits; undo reverts to the previous
crop in one step, not per-pixel.

### 1.3 Transform

Handles resize; corner handles preserve aspect by default for frames, with a
modifier to distort — **and distortion is flagged by preflight**, because a
stretched photograph is nearly always an accident. Rotation from just outside a
corner, snapping to 15° increments with a modifier to free it. All numeric
fields in the inspector are live and accept units and arithmetic.

### 1.4 Snapping

Snap targets: page edges, trim, safe area, gutter centre, margins, guides, grid,
other elements' edges and centres, and equal-spacing relationships. Threshold is
distance in **screen** pixels (constant felt behaviour at every zoom), not
document millimetres. Holding the snap-suspend modifier disables it. Alignment
guides appear only while they are actionable.

### 1.5 Layout cycling

The core loop, derived from **INFERRED** evidence that the page is the layout unit:

- **A / Q** — next / previous layout candidate, **left** page.
- **S / W** — next / previous layout candidate, **right** page.
- **⇧** with any of the above — apply to the whole spread.
- **Candidate strip** — press `L` to see all candidates as thumbnails at once and pick directly, rather than cycling blind.

Cycling is an index lookup into a precomputed array — it must never compute a
layout on the keystroke. Budget: **< 16 ms** from keypress to painted result.

---

## 2. Selection model

Single click selects the topmost element under the cursor. Click again on an
overlapping stack cycles downward. Marquee selects intersecting elements;
additive and subtractive modifiers apply. Double-click enters the element's edit
mode (crop for frames, text editing for text). Escape steps out one level:
edit → element → spread → nothing.

Groups select as a unit; entering a group selects within it. Locked elements are
never selected by marquee and show a distinct cursor.

---

## 3. Feedback rules

**RECOMMENDED, non-negotiable:**

1. **Every action produces visible confirmation within 100 ms**, even if the work takes longer. A placement shows the frame filled with the proxy immediately and sharpens when the higher-resolution tile arrives.
2. **Nothing blocks on background work.** Ingest, inference and export never gate interaction.
3. **Destructive actions state what will be lost** and are undoable regardless.
4. **Errors name the object.** "Missing: `IMG_4821.jpg` used on spread 14" — never "an error occurred".
5. **Progress that can be cancelled says so.** Progress that cannot must explain why.
6. **No spinner without a subject.** If we cannot say what is happening, we have a design problem, not a loading problem.

---

## 4. Keyboard model

**RECOMMENDED.** Every command is (a) in the command palette, (b) bindable, and
(c) discoverable in a searchable shortcut reference. The **INFERRED** thinness of
keyboard coverage in the category is a competitive opening, and this is how it is
taken.

### 4.1 Defaults

`⌘`/`Ctrl` is written as **Mod**.

**File & history**
| Action | Binding |
|---|---|
| New / Open / Save | Mod+N / Mod+O / Mod+S |
| Undo / Redo | Mod+Z / Mod+Shift+Z |
| Export | Mod+E |
| Command palette | Mod+K |
| Preferences | Mod+, |

**Navigation**
| Action | Binding |
|---|---|
| Next / previous spread | Page Down / Page Up, or ] / [ |
| First / last spread | Home / End |
| Spread view / page view / grid view | 1 / 2 / 3 |
| Presentation mode | F |
| Zoom in / out | Mod+= / Mod+− |
| Fit to window / 100% | Mod+0 / Mod+1 |
| Pan | Space-drag, or middle-drag |

**Panels**
| Action | Binding |
|---|---|
| Asset browser | Mod+Alt+1 |
| Inspector | Mod+Alt+2 |
| Spread filmstrip | Mod+Alt+3 |
| Preflight | Mod+Alt+4 |
| Proofing | Mod+Alt+5 |

*(The 1/2/3 panel grouping is **OBSERVED** in the reference product; it is a
sensible convention and we extend rather than diverge from it.)*

**Editing**
| Action | Binding |
|---|---|
| Cycle layout, left / right page | A·Q / S·W |
| Show all layout candidates | L |
| Nudge | Arrows (1 mm) |
| Fine nudge | Shift+Arrows (0.1 mm) |
| Coarse nudge | Alt+Arrows (10 mm) |
| Duplicate | Mod+D |
| Paste in place | Mod+Shift+V |
| Group / ungroup | Mod+G / Mod+Shift+G |
| Lock / unlock | Mod+L / Mod+Shift+L |
| Bring forward / send backward | Mod+] / Mod+[ |
| Bring to front / send to back | Mod+Shift+] / Mod+Shift+[ |
| Swap images between two frames | X |
| Replace image in frame | R |
| Enter crop | Return |
| Delete | Delete |
| Select all / deselect | Mod+A / Escape |

**Asset filters** — matching the **OBSERVED** convention, extended:
| Action | Binding |
|---|---|
| All / used / unused / missing | Mod+Ctrl+A / U / N / M |
| Low-resolution / flagged | Mod+Ctrl+L / F |

### 4.2 Rules

- No single-key binding fires while a text field or text element has focus.
- Every modal is dismissible with Escape and confirmable with Return.
- Bindings are stored in a user file, exportable, and importable — a studio can standardise across machines.
- Conflicts are detected at bind time and reported, never resolved silently.

---

## 5. Undo granularity

**RECOMMENDED.** Undo must match the user's mental model of "one thing I did",
which is rarely the same as "one mutation".

| User action | Undo steps |
|---|---|
| Drag an element 40 px | 1 (merged by key + 500 ms idle) |
| Type a caption | 1 per word boundary or 1 s pause |
| Crop adjustment session | 1 for the whole session |
| Apply a template | 1 |
| Auto-build the album | 1 |
| Reorder 10 spreads by dragging | 1 per drag |
| Replace an image | 1 |
| Delete a multi-selection | 1 |

Mechanism in [F](F-DOCUMENT-MODEL.md) §5.

---

## 6. Accessibility

Full keyboard reachability for every command. Focus is always visible. Minimum
contrast 4.5:1 for text and 3:1 for UI boundaries. No information conveyed by
colour alone — preflight severity carries an icon and a label as well as a
colour. Respects OS reduced-motion and font-size settings. Screen-reader labels
on all controls; the canvas exposes a structured element list as its accessible
representation rather than pretending to be an image.
