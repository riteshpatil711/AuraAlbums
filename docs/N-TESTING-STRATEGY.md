# N — Testing Strategy

The organising idea: **print correctness is a safety property.** A reprint costs
the photographer money and their client's confidence. It is tested like data
loss, not like a cosmetic bug.

---

## 1. Layers

| Layer | Scope | Runs |
|---|---|---|
| Unit | `core/`, `imaging/`, `catalog/` — pure logic | Every commit |
| Golden-image | `render/` output vs approved reference images | Every commit |
| Property | Geometry, crop solving, command invertibility | Every commit |
| Integration | Job queue, worker lifecycle, recovery | Every commit |
| Cross-platform determinism | macOS vs Windows byte equality | Every merge |
| Performance | The twelve budgets in [L](L-PERFORMANCE-ARCHITECTURE.md) §1 | Every merge |
| Fuzz | Decoders, project loader, spec loader | Nightly |
| Soak | Long editing sessions, memory growth | Nightly |
| Physical print | Real files, real labs | Per release |

`core/` tests run headless with no display server and no GUI libraries linked —
enforced by the build, so the layering in [J](J-API-ARCHITECTURE.md) §5 stays
true rather than aspirational.

---

## 2. Property tests

Properties are worth more than examples for a geometry engine, because they find
the cases nobody thought to write down.

| Property | Statement |
|---|---|
| Command invertibility | For any document *D* and command *C*: `revert(apply(D,C)) == D`, deep-equal |
| Command composition | Applying then reverting a composite equals identity |
| Crop containment | A solved crop always lies within source bounds and has positive area |
| Crop stability | Re-solving a crop for an unchanged aspect returns the same rect |
| Reflow idempotence | Reflowing to the same spec twice equals reflowing once |
| Geometry finiteness | No operation produces NaN or infinity from finite input |
| Z-order totality | Z-order remains a strict total order after any reorder operation |
| Save round-trip | `load(save(D)) == D` for any valid document |
| Migration monotonicity | Every migration chain from version *n* reaches current and validates |
| Journal replay | Snapshot + full journal replay equals the state before the kill |

---

## 3. Golden-image and determinism testing

This is where print correctness actually gets defended.

**Corpus:** a fixed set of documents exercising full-bleed spreads, gutter
spanning, extreme aspects (3:1 and taller than wide), rotation, text at small
sizes, OpenType features, borders, transparency-free compositing, and every
supported input format.

**For each:** `aura-render` output is compared to an approved reference at
**zero tolerance for geometry** and a tight perceptual tolerance for encoded
output. A diff produces a visual artefact in CI, so a reviewer sees what changed
rather than reading a number.

**Determinism assertions** ([H](H-RENDERING-ARCHITECTURE.md) §5):

1. macOS output is **byte-identical** to Windows output for every corpus document.
2. Output is invariant to `aura-render` worker count.
3. Output is invariant to export order and to machine load.
4. Re-running an export produces an identical file.

Assertion 1 is the load-bearing one. It is the reason export refuses the GPU, and
it must be checked on every merge or it will silently stop being true — which is
exactly how cross-platform rendering differences reach customers.

**PDF verification:** every exported PDF is re-opened and checked for page count,
page geometry in points, embedded profile presence, and PDF/X conformance keys.
An unverified PDF export is a claim, not a result.

---

## 4. Preflight verification — seeded defects

Success criterion **S4** requires preflight to catch 100% of seeded defect
classes. [B](B-FEATURE-INVENTORY.md) §9 specifies **15 checks**; **14** of them
are seeded here. The fifteenth — inconsistent margins across spreads — is
classed OPTIONAL and is a judgement call rather than a defect with a definite
right answer, so it carries unit tests but no seeded-defect case.

The corpus contains one document per class, each with a known, deliberately
introduced defect:

low effective DPI · element crossing trim without bleed · content violating safe
area · face inside the gutter band · face clipped at a frame edge · text overflow
· missing asset · missing font · non-uniform scaling · duplicate image in album ·
near-duplicates facing · page count invalid for spec · profile mismatch · empty
frame.

Each test asserts the check fires, the severity is right, the named element is
right, and — where one exists — the one-click fix resolves it without creating a
new defect. A preflight check without a seeded-defect test does not ship.

---

## 5. Recovery testing

Automated fault injection, because recovery code that is never exercised does not
work:

- `SIGKILL` at randomised points during editing; assert ≤ 2 s of commands lost and the document valid.
- Power-loss simulation during save; assert the previous or the new file exists, never a partial one.
- Disk-full during save, autosave and export; assert a clear error and no corruption.
- Truncated and corrupted journal; assert replay stops at the last good command and quarantines the tail.
- Corrupted catalog; assert rebuild from `project.json` plus filesystem rescan.
- Worker killed mid-job; assert lease expiry, reclaim, and completion by another worker.
- Stale worker binary against a newer catalog; assert the version handshake refuses.

---

## 6. Fuzzing

Coverage-guided fuzzing, nightly, with a persistent corpus:

- Every image decoder, seeded with valid files then mutated.
- The project loader, the lab-spec loader, the style-profile and template loaders.
- The font path, via the text layout entry point.

Any crash is a release blocker. Any hang beyond the per-file timeout is a bug.

---

## 7. Performance testing

The twelve budgets, run on both reference machines, on every merge, against
fixed synthetic projects (10 / 60 / 300 spreads; 100 / 1,000 / 3,000 assets).
Results are tracked over time so slow drift is visible before it becomes a
complaint. **A budget breach fails the build.**

---

## 8. Physical print verification

Software cannot verify this, and the whole product rests on it.

Per release: export the corpus to the top labs by usage, order real prints, and
inspect trim accuracy against the intended trim line, gutter behaviour, colour
against the soft proof, resolution at the stated DPI, and — most importantly —
whether anything preflight passed came back wrong.

**Every reprint caused by our output becomes a permanent regression test.** This
is slow and expensive and there is no substitute for it.

---

## 9. Manual test plan

Reserved for what automation genuinely cannot judge: whether generated layouts
look designed rather than computed, whether the canvas *feels* responsive at the
budgeted frame rate, whether error messages are comprehensible to a photographer
rather than to us, and whether a designer new to the product reaches a finished
album without being taught.

Run before each release with at least one designer who did not build it.
