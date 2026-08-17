# C — User Journeys

Each journey states the **friction budget**: the number of decisions and actions
the user should need. Budgets are design constraints, and violations are treated
as defects in review.

---

## J1 — First album, cold start

**Actor:** owner-operator photographer, first time using the product.
**Precondition:** a folder of 400 exported JPEG selects.
**Budget:** ≤ 12 decisions, ≤ 15 minutes to a complete draft.

1. Create project. Enter client name and event date. *(1 decision)*
2. Choose lab and album spec from presets, or enter a custom size. Bleed, gutter, safe area and valid page counts populate from the spec. *(2)*
3. Point at the folder. Ingest begins immediately and the browser fills with thumbnails as they arrive — **the user is never blocked by a progress bar.** Inference runs behind it.
4. Select all, or narrow by rating. *(1)*
5. Auto-build. The engine sequences by capture time, distributes across the target page count, and generates layouts. Draft appears spread by spread as it completes. *(1)*
6. Review at spread-grid zoom. Reorder by dragging spreads. *(n, uncounted — this is the work)*
7. On any page, press **A/Q** or **S/W** to cycle alternative layouts, or open the candidate strip to see them all at once. *(n)*
8. Preflight. Resolve anything flagged. *(≤4)*
9. Export with the lab's preset. *(1)*

**Failure modes designed for:** folder contains sub-folders and non-images (ignored, reported); some files are corrupt (marked bad, ingest continues); target page count is not achievable at the chosen density (offered explicit choices, never silently violated).

---

## J2 — Client revision round

**Actor:** photographer, album already delivered for proofing.
**Budget:** ≤ 20 minutes for a typical round of 12 notes.

1. Open project. Comments from Auralense appear docked, **each anchored to the element it refers to**.
2. Click a comment; the canvas navigates to that spread and selects that element.
3. Apply the change. The three common ones are all one action:
   - *"Can we use a different photo here?"* → drag the replacement onto the frame; crop and position are recomputed subject-aware, frame geometry untouched.
   - *"Can this be bigger?"* → resize; neighbours reflow if the layout is constraint-backed, or stay put if it is free-form.
   - *"Swap these two."* → select both, press the swap key.
4. Mark the comment resolved. *(1 per comment)*
5. Republish. Round number increments; the client sees only what changed.

**The design goal is that a revision costs one action.** Anything that costs
three is a defect in the interaction spec, not a fact of life.

---

## J3 — Studio designer, high volume

**Actor:** designs 6–10 albums a week to house styles.
**Budget:** near-zero mouse.

1. Open project from the start window or the command palette.
2. Apply house **style profile** — density, margins, symmetry bias, type styles — in one action.
3. Auto-build, then keyboard-only refinement: navigate spreads, cycle layouts, nudge, align, swap, replace, all without leaving the home row.
4. Batch-apply a type style change across every caption in the album.
5. Preflight, export, next album.

**What makes this possible:** every action is in the command palette, every
command is bindable, and the tool never opens a modal that the keyboard cannot
dismiss. See [E](E-INTERACTION-SPEC.md) §4.

---

## J4 — Second size from an existing album

**Actor:** photographer who sold a 12×36 parent album and two 8×24 copies.
**Budget:** ≤ 5 minutes, and the result must not need re-designing.

1. Duplicate album, choose the new spec.
2. The reflow pass re-solves each spread at the new aspect: relative positions and hierarchy are preserved, margins re-derive from the new spec, crops re-solve against the new frame aspects with subject-safety re-checked.
3. Preflight flags only what genuinely broke.
4. Export.

This is only possible because geometry is stored in millimetres and crops are
normalized to the source image rather than baked to pixels — see
[F](F-DOCUMENT-MODEL.md) §3. It is a direct consequence of an architectural
decision, which is why the decision is not negotiable.

---

## J5 — Recovery after a crash

**Actor:** anyone. **Budget:** zero decisions, zero data loss beyond 2 seconds.

1. Relaunch. The app detects an unclean shutdown.
2. It replays the command journal onto the last snapshot and reopens at the spread that was active, with selection restored.
3. A single dismissible notice states what was recovered.

No dialogue asking the user to choose between versions. The correct answer is
always "the newest consistent state", and asking is a way of transferring our
uncertainty to someone who has less information than we do.

---

## J6 — Missing originals

**Actor:** photographer designing on a laptop with the archive drive at the studio.

1. Open project. Originals are offline; **proxies are present, so the album opens and is fully editable.** Missing state is shown as a badge, not a blocker.
2. Design proceeds normally. Crop, layout, text and sequencing all work at proxy resolution.
3. Export is refused with a precise message naming the offline assets — this is the one operation that genuinely requires the originals.
4. Reconnect the drive; relink is automatic by recorded volume and path, with relink-by-folder and relink-by-filename as fallbacks.

**INFERRED** from a dedicated "missing images" filter in the reference product
that offline assets are routine. **RECOMMENDED** that being offline degrades
export only, never editing.

---

## J7 — Adopting a new lab

**Actor:** studio switching print suppliers.

1. Import the lab's spec file, or author one: trim size, bleed, gutter, spine formula, valid page counts, required file format, colour profile, naming convention.
2. Validate the spec against a test export; the report states exactly what the lab will receive.
3. Save and, optionally, share the spec file with other studios.

Lab specs are **data, not code** ([J](J-API-ARCHITECTURE.md) §3). A new lab must
never require a product release.
