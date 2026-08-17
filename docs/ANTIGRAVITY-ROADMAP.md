# AuraAlbums — Execution Roadmap for Antigravity

**Read this document fully before touching anything. Then read the specification
set. Then start.**

You are implementing a professional album-design desktop application. The
research, architecture and specification phase is **complete**. Twenty
specification documents already exist. Your job is to build what they describe —
not to redesign it, not to re-research it, and not to improvise where a document
already has an answer.

---

# PART 0 — Rules of engagement

## 0.1 The evidence contract (read this twice)

On previous work, five confirmed fabrications were caught — invented data
presented in the same confident tone as genuinely verified work. Because of that
history, the following is non-negotiable on this project:

**Every claim you make must be accompanied by the raw output of a command that
could have failed.**

| Not acceptable | Acceptable |
|---|---|
| "Tests pass." | The full `ctest` output, pasted, including the counts |
| "The budget is met." | The benchmark output with the measured number and the budget it is compared against |
| "Export is byte-identical." | `shasum -a 256` of both files, pasted, both hashes visible |
| "Implemented crop solving." | The test names that now pass, plus the diff stat |
| "Fixed the crash." | The reproduction that failed before, and its output now |
| "Qt 6.8 supports X." | The doc URL and the quoted sentence |

**A check that would pass whether or not the work was done proves nothing.**
Before you report a result, ask: *could this check have failed?* If not, it is
not evidence.

**If you did not run it, say you did not run it.** "Not verified" is an
acceptable status. A fabricated pass is not, and will be caught — every claim in
your logs will be independently re-run.

**Never invent:**
- Lab specifications, dimensions, bleed values or lab names. These have legal and financial consequences. If you need a spec for testing, use the clearly fictional one in `J-API-ARCHITECTURE.md` §3 and label it fictional.
- Benchmark numbers. Measure or report "not measured".
- Library capabilities. Quote the documentation with a URL.
- Test counts, file counts, or coverage percentages.

## 0.2 Do not modify the specification documents

`docs/A-*.md` through `docs/Q-*.md`, plus `RESEARCH-FINDINGS.md`,
`COMPETITIVE-MATRIX.md` and `DESIGN-SYSTEM.md`, are the contract. If
implementation reveals that a spec is wrong — and it will, several times —
**do not silently deviate.** Write a proposal in
`worklog/proposals/YYYY-MM-DD-<topic>.md` stating:

1. What the spec says.
2. What you found that contradicts it, with evidence.
3. What you propose instead.
4. What breaks if we keep the spec as written.

Then continue on other work and wait for a decision. Do not block the whole day
on one proposal.

## 0.3 Fetch details from the files — do not work from this summary

This roadmap tells you **what to build and in what order**. It deliberately does
not repeat the details. For every task below, the "Read first" line names the
documents that contain the actual specification. **Open and read them.** They
contain schemas, budgets, algorithms, field lists and rules that this roadmap
summarises in one line each.

Working from this roadmap alone will produce something that looks right and is
wrong in exactly the places that matter.

## 0.4 Escalate rather than invent

Stop and ask when: a spec is ambiguous in a way that changes the data model; a
spike result contradicts a locked decision; a third-party library does not do
what the spec assumed; or you are about to write something the spec does not
mention at all.

Batch questions into the daily log rather than blocking. Only a decision that
prevents all further progress justifies stopping.

---

# PART 1 — What has already been done, point by point

Do not redo any of this. Read it.

## 1.1 Research completed (black-box, public sources only)

Recorded in **`docs/RESEARCH-FINDINGS.md`**. Every finding is labelled
**OBSERVED / INFERRED / RECOMMENDED / UNKNOWN**. Preserve those labels if you
quote them.

Established facts you will rely on:

1. **Export formats** of the category reference: JPG, PDF, **PDF/X-3**, PSD, IDML. X-3 chosen because it accepts ICC-tagged RGB — we reached the same conclusion independently.
2. **The complete documented shortcut set** of the reference (12 shortcuts), including **A/Q for left-page layout cycling and S/W for right-page**. This is the single most important research finding: it means **the page, not the spread, is the layout unit**, and that layout candidates must be precomputed so cycling is an array index.
3. **Asset filter states**: all / used / unused / missing — implying path-linked assets and relink as a routine workflow.
4. **Editing scope**: the reference deliberately offers tone adjustment only and defers to Lightroom/Photoshop. We adopt the same boundary.
5. **170+ built-in lab specs**; troubleshooting is the third-largest documentation category — print-spec correctness is a persistent support cost in this category.
6. **The reference runs on Qt 6** — verbatim from its release notes, Windows in 2025.3.1, macOS in 2025.6.0. It shipped native Apple Silicon support only in 2025.6.0.
7. **Public criticism**: sluggish on large projects, very limited text formatting, poor image preview, and reputational damage from converting lifetime licences to subscription.
8. **Print domain**: bleed commonly 3 mm, safe area 0.25 in, 300 dpi working resolution, flush-mount spans the gutter.
9. **Qt facts**: RHI targets Metal/D3D12; `QQuickPaintedItem` is a two-step indirect surface; `QColorSpace` supports **RGB/Gray ICC only**; `QPdfWriter` gained CMYK and `QPdfOutputIntent` in 6.8; LGPLv3 requires dynamic linking and shipping Qt source; **Qt Qml Compiler is GPL-only**, so no QML AOT compilation.

## 1.2 Decisions locked (do not reopen)

| # | Decision | Value |
|---|---|---|
| D1 | Product shape | Standalone desktop app; publishes to Auralense for proofing |
| D2 | Audience | Commercial product sold to photographers |
| D3 | Album conventions | **Format-agnostic**; opinion supplied by swappable style profiles |
| D4 | Platforms | **macOS and Windows released together** |
| D5 | Image formats | JPEG, PNG, HEIC, TIFF, flat PSD. **No RAW** |
| D6 | AI | **On-device, in v1.** No cloud inference at any tier |
| D7 | Framework | **Qt 6, C++/QML end to end** |
| D8 | Process topology | **T3** — `aura-app` / `aura-ingest` / `aura-render` |
| D9 | Business model | **Undecided by design.** Entitlement decoupled; no billing |
| D10 | Qt licensing posture | **LGPLv3-compliant from commit one**; commercial licence stays optional |

## 1.3 Specification documents written

All twenty exist in `docs/`. This is what each contains — read the one relevant
to your current task:

| File | Contains |
|---|---|
| `00-INDEX.md` | Index, labelling convention, locked decisions |
| `RESEARCH-FINDINGS.md` | All research, labelled, with source URLs |
| `A-PRD.md` | Problem, users, goals, **non-goals**, 8 success criteria (S1–S8), product principles |
| `B-FEATURE-INVENTORY.md` | ~140 features across 12 categories, each with priority class and sub-project |
| `C-USER-JOURNEYS.md` | 7 journeys (J1–J7) each with a friction budget |
| `D-SCREEN-MAP.md` | Every screen, panel, state, and the modal policy |
| `E-INTERACTION-SPEC.md` | Direct manipulation, selection, feedback rules, **~50 keyboard defaults**, undo granularity, accessibility |
| `F-DOCUMENT-MODEL.md` | Entity tree, all core types with fields, command/history design, validation invariants, versioning |
| `G-STORAGE-MODEL.md` | Bundle layout, **full SQLite schema**, derivative tiers, autosave/journal/recovery, integrity ladder |
| `H-RENDERING-ARCHITECTURE.md` | The two-path rule, scene-graph requirements, export pipeline, **Lanczos resampling**, colour management, determinism guarantees |
| `I-LAYOUT-ENGINE.md` | Template grammar, the 7-term scoring function **with weights**, style profiles, crop solving, reflow, budgets |
| `J-API-ARCHITECTURE.md` | Process contracts, **job-lease protocol**, lab-spec JSON schema, Auralense bridge, module boundaries |
| `K-AI-ARCHITECTURE.md` | Governance, 4 models with size budgets, per-feature Input→Processing→Output→Control→Failure, what we will not build |
| `L-PERFORMANCE-ARCHITECTURE.md` | **12 budgets (B1–B12)**, memory table, virtualization, concurrency, startup, measurement |
| `M-SECURITY-MODEL.md` | Threat model, trust boundaries, egress rules, entitlement interface, platform integration, supply chain |
| `N-TESTING-STRATEGY.md` | 9 test layers, 10 property tests, golden-image and determinism assertions, 14 seeded defect classes, fuzzing, physical print verification |
| `O-ROADMAP.md` | Sub-projects P0–P10, dependency graph, milestones M1–M7 |
| `P-RISK-REGISTER.md` | 10 ranked risks (R1–R10) with mitigations and retirement conditions |
| `Q-UNKNOWNS.md` | 9 technical spikes (U1–U9), 5 product unknowns, deferred decisions, 5 stated assumptions |
| `COMPETITIVE-MATRIX.md` | Reference vs ours vs improvement, plus where we are deliberately behind |
| `DESIGN-SYSTEM.md` | Colour tokens, typography, spacing, component inventory, iconography, motion, writing rules |

---

# PART 2 — Daily logging protocol

**This is mandatory and it is how your work gets checked.** A day without a log
is a day that did not happen.

## 2.1 Structure to create

```
worklog/
├─ daily/YYYY-MM-DD.md          one file per working day
├─ weekly/YYYY-Www.md           one summary per week
├─ evidence/YYYY-MM-DD/         raw command output, benchmark results, screenshots
├─ proposals/                   spec-change proposals (see §0.2)
├─ spikes/                      spike reports U1–U9
└─ decisions/ADR-NNN-*.md       architecture decision records
```

## 2.2 Daily log format — use exactly this

```markdown
# YYYY-MM-DD

## Sub-project / task
P2 — canvas editor · task P2.4 snapping

## Status
IN PROGRESS | BLOCKED | DONE

## What I did
- Concrete, specific. Files touched with paths. No "worked on the canvas".

## Evidence
Every claim below has a command and its raw output in evidence/YYYY-MM-DD/.

| Claim | How verified | Result | Evidence file |
|---|---|---|---|
| 47 snapping tests pass | `ctest -R snap` | 47/47 | ctest-snap.txt |
| B2 transform commit under 16ms | `bench_transform` | p99 = 11.3 ms | bench-transform.txt |

## What I did NOT verify
- Be explicit. This section existing and being honest is more valuable to me
  than the rest of the log.

## Blocked / questions
- Numbered. Each states what decision would unblock it.

## Spec deviations
- None, or a link to worklog/proposals/...

## Next
- What tomorrow starts with.

## Time
- Rough hours per task.
```

## 2.3 Weekly summary

Every Friday: milestone progress against `O-ROADMAP.md`, budgets currently
measured vs their targets, risks that moved, spikes closed, and **a list of
everything claimed this week that has NOT been independently verified**.

## 2.4 Commit discipline

- One logical change per commit. Branch per sub-project: `p2-canvas`, `p5-export`.
- Commit messages state **what was verified**, not only what changed:
  ```
  P2: implement edge and centre snapping

  Verified: 47 new tests in tests/canvas/snap_test.cpp pass (ctest -R snap).
  Snap threshold measured constant in screen px across zoom 10%-800%.
  NOT verified: behaviour on fractional display scale factors.
  ```
- Never commit generated build output, model binaries over 10 MB without LFS, or anything under `build/`.

---

# PART 3 — Phase 0: before any product code

Do these in order. None is optional. Expected: the first working week.

## Task 0.1 — Toolchain and repository skeleton
**Read first:** `J-API-ARCHITECTURE.md` §5, `M-SECURITY-MODEL.md` §6.

- CMake ≥ 3.28, C++20. Qt 6.8 or later (needed for `QPdfWriter` CMYK and `QPdfOutputIntent`).
- Dependency management pinned by exact version and hash: Conan or vcpkg, your call — record it as ADR-001.
- Create the module directories exactly as specified: `core/`, `imaging/`, `render/`, `catalog/`, `infer/`, `app/`.
- **Enforce the layering in the build**: `core/` must compile and its tests must run with **no GUI libraries linked and no display server**. Add a CI job that proves this. This single gate is what keeps the architecture honest for the next two years.

**Done when:** `cmake --build` succeeds on both macOS and Windows; `core/` tests run headless in CI; the layering job fails if someone adds a Qt Quick include to `core/`.

## Task 0.2 — CI from day one
**Read first:** `N-TESTING-STRATEGY.md`.

Both platforms. Jobs: build · unit tests · headless `core/` test · licence check · format/lint. Add the golden-image and determinism jobs as stubs now so they are wired before there is anything to run in them.

**Licence check is a hard gate:** a GPL-only Qt module entering the build must fail CI. The list is in `RESEARCH-FINDINGS.md` §3 — Qt Qml Compiler, Qt Quick 3D, Qt Graphs and eleven others. **This means QML ahead-of-time compilation is off the table; do not enable `qmlsc`.**

## Task 0.3 — Run the early spikes
**Read first:** `Q-UNKNOWNS.md` §2, `P-RISK-REGISTER.md`.

Run these **now**, before they can invalidate weeks of work. Each produces a report in `worklog/spikes/`.

| Spike | Question | Why now |
|---|---|---|
| **U2 / R2** | Can a notarized, hardened-runtime macOS bundle with **dynamically linked Qt** satisfy LGPL relink obligations? | If this fails, the licensing posture changes and it affects packaging from the start |
| **U4 / R6** | Does a QML canvas using **custom scene-graph nodes** hold 60 fps with 20 textured quads on **integrated Windows graphics**? | If it fails, the canvas approach changes before P2 is written |
| **U1 / R4** | Does `QPdfWriter` produce conformant PDF/X-3 with per-image ICC profiles on raster-heavy pages? | Determines whether we write our own PDF writer — a week either way |
| **U3 / R5** | Is byte-identical output across macOS and Windows achievable through our dependency chain? | Prototype: decode one JPEG, Lanczos-resample, LittleCMS transform, JPEG encode, compare `shasum` across platforms |
| **U5** | HEIC patent-licensing obligations for commercial desktop distribution | Determines whether HEIC ships at all |

**Spike report format:** question · method · raw output · answer · what changes as a result. A spike whose report contains no command output has not been done.

**Do not proceed past Phase 0 with U2, U3 and U4 unresolved.** They are the three that can invalidate the architecture.

---

# PART 4 — The build, sub-project by sub-project

Order is from `O-ROADMAP.md` and is a dependency order, not a preference.
**Do not start a sub-project before its predecessor's exit criteria are met and
evidenced.**

## P0 — Foundations · no UI
**Read first:** `F-DOCUMENT-MODEL.md` (all), `G-STORAGE-MODEL.md` §§1,4,5,6.

| # | Task | Notes |
|---|---|---|
| P0.1 | Entity types and the tree | Every field in F §3. **Geometry in millimetres as `double`, never pixels** |
| P0.2 | `Transform`, geometry primitives | Rotation about centre; no skew in v1 |
| P0.3 | Command interface, dispatcher, `MutationToken` | **The document must expose no public mutators.** Compiler-enforced, not discipline-enforced |
| P0.4 | Command stack with merge keys | Merge behaviour per `E-INTERACTION-SPEC.md` §5 |
| P0.5 | Composite commands | Auto-build, template apply, multi-delete = one undo step |
| P0.6 | Bundle read/write, atomic writes | write-temp → fsync → rename → fsync dir. Never edit in place |
| P0.7 | Journal + snapshot autosave | ≤ 2 s behind the user; snapshot every 50 commands or 5 min |
| P0.8 | Recovery: replay, quarantine tail | **No version-choice dialogue.** Newest consistent state |
| P0.9 | Validation invariants | F §6. Repair is allowed; **silent repair is not** |
| P0.10 | Schema migrations | Forward-only, pure, individually tested against fixtures |

**Exit criteria — all evidenced:**
- All 10 property tests in `N-TESTING-STRATEGY.md` §2 pass. Paste the output.
- `SIGKILL` fault injection at 100 randomised points: ≤ 2 s of commands lost, document valid every time. Paste the harness output.
- `core/` tests run with no display server. Paste the CI job output.
- Save round-trip is byte-identical on macOS and Windows for the fixture set (`G` §6). Paste both hashes.

**Do not build any UI in P0.** The temptation will be strong. Resist it — the
value of P0 is that it is provably correct without one.

## P1 — Asset pipeline
**Read first:** `G-STORAGE-MODEL.md` §§2,3, `J-API-ARCHITECTURE.md` §§1,2, `B-FEATURE-INVENTORY.md` §3.

| # | Task | Notes |
|---|---|---|
| P1.1 | Catalog schema + migrations | The SQL in G §2 is the specification. WAL mode |
| P1.2 | Job queue with leasing | The exact protocol in J §2.1. Heartbeat, expiry, reclaim, 3 retries then quarantine |
| P1.3 | `aura-ingest` process + lifecycle | Version handshake **mandatory** — a stale worker must refuse a newer catalog |
| P1.4 | Decoders: JPEG, PNG, TIFF, HEIC, flat PSD | Hard limits **before** decode: max dimensions, max decompressed size, per-file timeout |
| P1.5 | Derivative pyramid: thumb 512, proxy 2560 | Content-addressed by `hash(assetId + mtime + tier + modelVersion)` |
| P1.6 | EXIF extraction | Capture time, orientation, camera, lens, embedded profile |
| P1.7 | Filesystem watcher, external-edit detection | Regenerates derivatives automatically |
| P1.8 | Relink: single / folder / by-name | Volume UUID + relative path + size + mtime + hash prefix |
| P1.9 | Offline handling | **Editing works fully from proxies. Only export requires originals** |
| P1.10 | Browser filters and sorts | all/used/unused/missing/low-res/flagged; `usage` table maintained by the dispatcher |

**Exit criteria — all evidenced:**
- Budget **B7**: ≥ 12 images/s for 24 MP JPEG on 8 performance cores. Paste the measurement.
- 3,000-asset ingest completes; catalog < 100 MB. Paste `ls -la` and the timing.
- A deliberately corrupt file quarantines the asset and **does not kill the editor**. Paste the reproduction.
- Relink works after renaming the source volume. Paste the before/after.
- Externally edited file regenerates its derivative within 5 s. Paste the log.

## P3 — Album spec and lab specs
**Read first:** `F-DOCUMENT-MODEL.md` §3.4, `J-API-ARCHITECTURE.md` §3, `C-USER-JOURNEYS.md` J7.

Tasks: `AlbumSpec` type · geometry solving for bleed/trim/safe area/gutter/spine · lab-spec JSON schema and loader · strict validation with bounded numeric ranges · spec authoring and validation UI · spec versioning with a change summary on upgrade.

**Two hard rules:**
1. **Lab specs are pure data. No expressions, no scripts, no evaluated strings** — spine formulas are fixed identifiers with numeric parameters. A shareable format with an expression evaluator is a remote-code-execution vector.
2. **Do not invent or bundle any real lab's specification.** Use the fictional example in `J` §3 for tests, labelled fictional. Real specs come from the user or from labs that publish or permit them.

**Exit:** geometry unit tests pass; an authored spec round-trips; page-count rules enforced; a malformed spec is rejected with a specific message.

## P2 — Canvas editor
**Read first:** `H-RENDERING-ARCHITECTURE.md` §2, `E-INTERACTION-SPEC.md` (all), `D-SCREEN-MAP.md`, `L-PERFORMANCE-ARCHITECTURE.md` §§1,3,4, `DESIGN-SYSTEM.md`.

| # | Task | Notes |
|---|---|---|
| P2.1 | QML shell, panels, docks | Design system tokens from day one, not retrofitted |
| P2.2 | Canvas as custom `QQuickItem` | **`QQuickPaintedItem` is PROHIBITED for canvas content.** `QSGGeometryNode` + `QSGTexture` in `updatePaintNode` |
| P2.3 | Texture cache | Bounded by **VRAM budget**, keyed by spread distance ±2, not pure LRU |
| P2.4 | Selection, marquee, cycling through overlaps | |
| P2.5 | Transform handles, numeric entry | Fields accept units and arithmetic: `120mm`, `4.75in`, `= 120/2` |
| P2.6 | Snapping and alignment guides | Threshold in **screen pixels**, constant felt behaviour at every zoom |
| P2.7 | Overlays: bleed, trim, safe area, gutter, low-res | Preview-only. Structurally incapable of reaching export |
| P2.8 | Crop mode with **face overlay** | You see what you are about to cut |
| P2.9 | Z-order, group, lock, align, distribute | |
| P2.10 | Spread operations and filmstrip | Virtualized, delegate recycling **on** |
| P2.11 | Asset browser | Virtualized; shallow delegates; async image provider |
| P2.12 | Keyboard model + command palette | All ~50 defaults in `E` §4.1; every command bindable |
| P2.13 | Views: spread, page, grid, presentation | |

**Exit criteria — measured on BOTH reference machines including the
integrated-graphics Windows box:**
- **B1** 60 fps sustained pan/zoom, 20 frames/spread, no frame > 33 ms
- **B2** transform commit < 16 ms · **B4** spread switch < 2 s cold / < 200 ms warm
- **B5** drop → first paint < 400 ms · **B11** undo < 50 ms · **B12** keystroke → response < 100 ms
- Every command present in the palette and bindable; ≥ 80% of operations keyboard-reachable (criterion S8). Enumerate them — a count, with the list.

**Paste the frame-time HUD output and the benchmark numbers. "Feels smooth" is
not a measurement.**

## P5 — Export · reaching this completes the first shippable product
**Read first:** `H-RENDERING-ARCHITECTURE.md` §§1,3,4,5, `N-TESTING-STRATEGY.md` §3.

| # | Task | Notes |
|---|---|---|
| P5.1 | `aura-render` process, headless | **QtGui only. No Qt Quick. No GPU. Ever.** |
| P5.2 | Lanczos-3 resampler + box prefilter | Linear light, 16-bit intermediate. Prefilter when reduction > ~3× |
| P5.3 | LittleCMS colour pipeline | LittleCMS owns **all** transforms. `QColorSpace` cannot represent CMYK |
| P5.4 | Encoders: JPEG, TIFF, PNG | Pinned versions and settings — determinism depends on it |
| P5.5 | PDF and PDF/X-3, X-1a | Per spike U1: `QPdfWriter`, or our own writer |
| P5.6 | Geometry: bleed, trim, gutter collapse | H §3.5 |
| P5.7 | Presets and naming templates | Live filename preview |
| P5.8 | Parallel, resumable export | Worker count derived from **RAM ÷ page-buffer size**, not core count |
| P5.9 | **Verification pass** | Re-open every written file; check dimensions, profile, page count |
| P5.10 | Export report | Includes preflight state at export time |

**Exit criteria — the most important in the project:**
- Golden-image corpus passes at **zero geometry tolerance**.
- **macOS output is byte-identical to Windows output for every corpus document.** Paste both hash lists in full.
- Output invariant to worker count, export order and machine load. Three runs, three identical hash sets, pasted.
- PDF/X conformance verified by an **external checker**, not by inspection.
- **B9**: ≤ 8 s per 12×36″ spread at 300 dpi per worker.

### ▓ At this point you have a shippable product. Stop and report. ▓
Import → configure → place manually → export print-ready files. Do not continue
to P4 until this is demonstrated end to end with a real folder of photographs and
a real exported file opened and inspected.

## P4 — Layout engine
**Read first:** `I-LAYOUT-ENGINE.md` (all).

Tasks: template grammar with the bounded ratio set · candidate enumeration with pruning during generation · the **7-term scoring function with the specified weights** · `subjectSafety` as a **hard gate**, not a smooth cost · candidate cache keyed by `(pageId, photoSet, styleProfile, specVersion)` · style profiles · distribution and sequencing · A/Q/S/W cycling · candidate strip on `L` · saved templates · reflow to another album size.

**The critical constraint:** **B3 — cycling must be < 16 ms, a cache lookup.**
If your implementation computes a layout on the keystroke, it is wrong regardless
of how fast it happens to be on your machine.

**The weights in `I` §3.4 are explicitly unmeasured starting points.** Do not
report them as validated. Calibration against ≥ 10 real albums is a separate task
requiring the user's judgement — flag it, do not do it yourself.

**Exit:** B3 and B8 met and pasted; reflow idempotent (property test); candidates deduplicated by structural signature.

## P7 — Typography
**Read first:** `B-FEATURE-INVENTORY.md` §7, `H-RENDERING-ARCHITECTURE.md` §4.

HarfBuzz shaping in **both** paths — preview and export must agree on line breaks. Full control set with real units. OpenType features. Paragraph and character styles. Overflow detection. Font subsetting and embedding. **A missing font is a preflight error, never a silent substitution.**

**Exit:** preview and export line breaks identical across the corpus — assert it programmatically, do not eyeball it.

## P6 — Preflight
**Read first:** `B-FEATURE-INVENTORY.md` §9, `N-TESTING-STRATEGY.md` §4.

All 15 checks. Each reports severity, the named element, a plain-language explanation, and a one-click fix where one exists.

**Exit:** 100% of the 14 seeded defect classes caught, with correct severity and correct named element, and each one-click fix resolves without creating a new defect. **One test per class. A check without a seeded-defect test does not ship.**

## P8 — On-device AI
**Read first:** `K-AI-ARCHITECTURE.md` (all).

Four models in `aura-ingest`, ≤ 60 MB total. Subject-aware crop, layout scoring terms, near-duplicate grouping, scene grouping, model versioning.

**Absolute constraints:**
- **No cloud inference at any tier.** No image, derivative, embedding or image-derived metadata leaves the machine.
- **No face recognition, no identity embeddings.** Detection only.
- **Nothing is ever auto-removed** — not by quality score, not by duplicate detection.
- **Manual crops are never re-solved automatically.**
- CPU path is the reference; accelerated providers must match within tolerance in CI.

**Exit:** every feature degrades correctly with inference absent — verify by deleting the inference table and confirming the app still works as a purely geometric tool.

## P9 — Auralense proofing bridge
**Read first:** `J-API-ARCHITECTURE.md` §4, and on the Auralense side `auralense/ANTIGRAVITY_ALBUM_PROOFING_BRIEF_V2.md`.

Structured publish with element ids · comments anchored to elements · round tracking · approval state · **PDF fallback as a first-class path**.

**This requires a corresponding Auralense-side change. Do not start it
unilaterally** — flag it as a joint milestone and wait.

## P10 — Commercial shell
**Read first:** `M-SECURITY-MODEL.md` §§4,5, `D-SCREEN-MAP.md` §§1,7, `DESIGN-SYSTEM.md`.

Start window · preferences · **entitlement module with no billing** · update channel (Sparkle / WinSparkle) · opt-in crash reporting with redaction · onboarding and sample project · installers, signing, notarization · **published LGPL compliance artefacts**.

**Entitlement rules:** the core never imports it; `Indeterminate` grants a generous offline grace period; expiry never makes existing projects unopenable or un-exportable.

---

# PART 5 — Things I am adding that were not asked for

## 5.1 Architecture Decision Records
Every decision where a reasonable engineer could have gone the other way gets an ADR in `worklog/decisions/`: context, options, decision, consequences. A future maintainer must inherit the arguments, not only the conclusions. This is a mitigation for risk **R10**.

## 5.2 A "could this check have failed?" line in every test PR
One sentence per test suite. Tests that cannot fail are worse than no tests, because they produce false confidence.

## 5.3 Performance from P2, never retrofitted
Budgets enforced in CI from the first canvas commit. Retrofitted performance in a canvas application is a rewrite, and this is the specific failure the incumbent is publicly criticised for.

## 5.4 A crash and data-loss log
`worklog/incidents/`. Every crash and every instance of lost work during development, with the reproduction. This is the corpus for the recovery test suite, and it is more valuable than any feature.

## 5.5 Every reprint becomes a regression test
When physical print verification (`N` §8) finds a defect, the file becomes a permanent golden-image case. This is the only mechanism that stops the same print bug twice.

## 5.6 Do not build the sample project last
Build it at M3 and keep it working. It is the fastest end-to-end smoke test available and it doubles as onboarding.

## 5.7 Strings externalised from day one
Not because we are localising now, but because retrofitting string extraction across a QML application is miserable and it forecloses an option cheaply.

## 5.8 The non-goals are enforced in review
`A-PRD.md` §4 lists what this product is not. Scope creep in a project this size is risk **R7**, the highest-likelihood risk in the register. If you find yourself building a photo editor, a RAW converter, a page-layout application or a CRM, stop.

## 5.9 Weekly: list what has NOT been verified
The most useful section of your weekly summary. An honest list of unverified claims is worth more than a long list of verified ones, because it tells me where to look.

---

# PART 6 — Definition of done

A task is done when **all** of these are true. Not most.

1. It does what the specification document says — cited by document and section.
2. Tests exist, they could fail, and they pass. Output pasted.
3. Relevant performance budgets measured and within target. Numbers pasted.
4. It works on **both** macOS and Windows. Evidenced on both.
5. No new CI failures, including the layering and licence gates.
6. The daily log records it with evidence.
7. Anything not verified is explicitly listed as not verified.
8. No specification document was modified. Any deviation is a proposal.

---

# PART 6.5 — Standing requirements (apply to every milestone)

## 6.5.1 Ship an installable macOS `.dmg` at every milestone

**This is a hard requirement from the first week, not a release-time activity.**
I need to install the app on a MacBook and see the UI, the work in progress, and
the actual output — screenshots and logs are not a substitute for using it.

- A `.dmg` is produced by CI on every merge to a milestone branch, and by hand on request.
- Naming: `AuraAlbums-<milestone>-<YYYYMMDD>-<shortsha>.dmg` — e.g. `AuraAlbums-M2-20260901-a3f91c2.dmg`.
- Drop it in `builds/` with a matching `builds/<same-name>.md` stating: what works, what is stubbed, what is known broken, and what specifically to look at.
- **Apple Silicon native**, per decision D4 and the competitive note in `COMPETITIVE-MATRIX.md`. A universal binary is fine; a Rosetta-only build is not.

**Signing, stated honestly:** proper notarization needs a paid Apple Developer
account. Until that exists, ship an **ad-hoc signed** `.dmg` and put the exact
first-run instructions in the build note (right-click → Open, or the
`xattr -dr com.apple.quarantine` command). **Do not claim a build is notarized
when it is not**, and do not silently disable Gatekeeper protections on my
machine. Flag when the developer account becomes the blocker.

**A "walking skeleton" DMG is due at the end of Phase 0** — an app that launches,
shows the shell with real Auralense-derived styling, and does almost nothing
else. Its purpose is to prove the packaging pipeline works before there is
anything to lose, and to let me see the visual direction immediately.

**Per-milestone DMG expectations:**

| Milestone | What I should be able to do in the DMG |
|---|---|
| Phase 0 | Launch; see the styled shell; About shows version and build sha |
| M1 | Point at a folder, watch 3,000 photos ingest, browse and filter them |
| M2 | Design a spread by hand, undo everything, see overlays and snapping |
| **M3** | **Import → configure → place → export a real printable file** |
| M4 | Auto-build an album and cycle layout candidates |
| M5 | Typography and preflight |
| M6 | Subject-aware crop |
| M7 | Publish to Auralense; installers on both platforms |

## 6.5.2 The UI must look like Auralense

**Read first:** `DESIGN-SYSTEM.md` (rewritten for this), and the source of truth
`auralense/design_guidelines.json`.

AuraAlbums and Auralense are one product family. Chrome — panels, toolbars,
dialogs, start window, preferences — uses **Auralense tokens unmodified**:
`#0A0A0C` base, `#141417` surface, white accent, `rgba(255,255,255,0.05)`
borders, glass and flat-card surface treatments, 2xl card radii, full-radius
buttons, Cabinet Grotesk headings, Manrope body, and the uppercase
`0.2em`-tracked overline.

**One deliberate exception, and do not "fix" it:** canvas affordances —
selection handles, snap guides, crop overlays — may **not** use Auralense's white
accent, because white is invisible against a white album page and against high-key
photographs. `DESIGN-SYSTEM.md` §1.2 specifies the canvas palette. This is
divergence for a functional reason.

**Two things to verify rather than assume:**
1. Cabinet Grotesk and Manrope licences must permit redistribution inside a commercial desktop application. Web usage on Auralense does not grant that by itself. Check, report the finding with the licence text, and fall back to system faces if it does not hold.
2. Auralense's spacing scale is built for marketing pages and is far too loose for a tool. Use the desktop scale in `DESIGN-SYSTEM.md` §2, not the web one.

Every DMG build note includes screenshots so the visual match can be judged
directly.

## 6.5.3 Auralense interconnection — full scope

`J-API-ARCHITECTURE.md` §4 specifies the proofing bridge. The broader
integration, in priority order:

| # | Capability | Direction | Sub-project |
|---|---|---|---|
| 1 | **Publish album for proofing** — structured spreads with element ids, 1600 px proof derivatives | AuraAlbums → Auralense | P9 |
| 2 | **Comments and approvals** anchored to `elementId`, resolving to a canvas selection | Auralense → AuraAlbums | P9 |
| 3 | **Import a project from Auralense** — client, event, date, album spec pre-filled from the CRM record | Auralense → AuraAlbums | P9 |
| 4 | **Import culled selects** — pull the photographer's chosen set straight from the Auralense gallery instead of hunting a folder | Auralense → AuraAlbums | P9 |
| 5 | **Round and approval state** written back so the CRM shows album status | AuraAlbums → Auralense | P9 |

**Hard constraints, no exceptions:**
- Auth is a **scoped API token in the macOS Keychain**. Never in the project bundle, never in preferences, never in logs.
- **No face vectors, no identity data, no original-resolution imagery** crosses the bridge — consistent with the Auralense egress principle.
- **Every integration point degrades.** With no Auralense account, no network, or an old Auralense build, AuraAlbums remains fully usable via folder import and PDF proof export. The bridge is a fast path, never a dependency.
- Items 3–5 require Auralense-side endpoints that **do not exist yet**. Specify them, propose them in `worklog/proposals/`, and **do not modify the Auralense codebase** without an explicit go-ahead. It is a live product.

---

# PART 7 — First actions, in order

1. Read `docs/00-INDEX.md`, then `A-PRD.md`, then `O-ROADMAP.md`. **Then this document again.**
2. Create the `worklog/` structure. Write day one's log.
3. Task 0.1 — toolchain, module skeleton, layering gate.
4. Task 0.2 — CI on both platforms, with the licence gate live.
5. Task 0.3 — spikes **U2, U4, U3** first; they can invalidate the architecture. Then U1, U5.
6. Task 0.4 — the **walking-skeleton `.dmg`**: an app that launches, shows the Auralense-styled shell, and reports its version and build sha. Ship it to `builds/` with a build note and screenshots.
7. Report spike results with raw output before starting P0.

**Do not start P0 until the spikes are reported and the results accepted.**
**Do ship the walking-skeleton DMG before then** — it proves the packaging
pipeline and lets the visual direction be judged while the spikes run.
