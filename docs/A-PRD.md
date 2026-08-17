# A — Product Requirements

## 1. The problem

A wedding photographer finishes a job with 3,000–8,000 frames. The couple has
bought an album. Between those two facts sits ten to twenty hours of work that
almost nobody enjoys: culling to a story, sequencing it, fitting it to a fixed
page count, cropping to frames that were designed before the photographs existed,
checking that no face sits in the gutter, exporting to whatever the lab demands,
and — after the couple's revisions — doing a meaningful part of it again.

The tools that exist split into two families, and each fails at the other's job.

**Album-specific tools** are fast at generating layouts and weak at everything
around them: thin typography, thin keyboard control, degradation on large
projects, and revision cycles that live in email. **General layout tools**
(InDesign, Affinity Publisher) are precise and typographically serious but know
nothing about photographs, aspect ratios, faces, gutters or lab specifications,
so every album is assembled by hand.

**The gap AuraAlbums targets:** a tool with the layout automation of the first
family and the precision, keyboard control and typographic seriousness of the
second, that treats the photograph — not the page — as the primary object.

## 2. Users

**Primary — the owner-operator photographer.** Shoots the wedding, designs the
album, deals with the couple. Time-poor, technically competent, not a designer.
Judges software by how fast it gets to a design they are not embarrassed by.

**Secondary — the studio album designer.** Designs albums all day, often for
several photographers. Volume is their constraint. Cares intensely about
keyboard speed, templates, consistency across albums, and never redoing work.

**Tertiary — the outsourced design service.** Designs albums for many studios to
each studio's house style. Needs style profiles, batch operations, and clean
handoff of an editable project rather than a flat PDF.

**Not a user:** the consumer photo-book buyer. Consumer book tools are a
different product with a different price, and chasing them would compromise
every decision in this specification.

## 3. Goals

1. **From a folder of selects to a designed album faster than any tool available**, without the result looking automated.
2. **Never lose work.** Crash, power loss and full disk are recoverable events, not disasters.
3. **Export that is correct the first time.** A file that passes preflight prints without a reprint.
4. **Stay responsive at professional scale** — 3,000 images, 300 spreads — with performance defined as a testable budget, not an aspiration.
5. **Keep the photographer in control.** Automation proposes; the designer disposes. Every automatic decision is visible, explicable and overridable.
6. **Non-destructive throughout.** Nothing the tool does is unrecoverable, and the original files are never modified.

## 4. Non-goals

Stated as firmly as the goals, because scope discipline is what makes the goals
achievable.

- **Not a photo editor.** Tone, colour and retouching belong in Lightroom, Capture One and Photoshop. We honour external edits by relinking; we do not compete. (**OBSERVED** that the reference product draws this same line, and it is the right line.)
- **Not a RAW converter.** v1 consumes exported JPEG/PNG/HEIC/TIFF/flat-PSD. A RAW pipeline that does not match the photographer's own conversions is worse than no RAW pipeline.
- **Not a page-layout application.** No master pages, no long-document flow, no data merge.
- **Not a gallery, CRM or delivery platform.** That is Auralense. We publish to it; we do not duplicate it.
- **Not a collaborative multi-user editor** in v1. One designer, one project, one machine.
- **Not a print broker.** We produce lab-correct files. We do not take orders or handle money.

## 5. Success criteria

Measurable, and each one is testable.

| # | Criterion | Target |
|---|---|---|
| S1 | Import → first complete draft album, 60 spreads, from 400 selects | **< 15 minutes** of designer time |
| S2 | Designer time to apply one round of client revisions to a 60-spread album | **< 20 minutes** |
| S3 | Exports that pass lab intake without a spec query | **> 99%** |
| S4 | Preflight catches a deliberately seeded print defect | **100%** of the seeded defect classes in [N](N-TESTING-STRATEGY.md) |
| S5 | Canvas interaction at 20 frames/spread | **60 fps sustained** (see [L](L-PERFORMANCE-ARCHITECTURE.md)) |
| S6 | Work lost after a hard kill mid-edit | **≤ 2 seconds** of commands |
| S7 | Project opened one year later on the other OS | Renders identically; **byte-identical export** |
| S8 | Fraction of album design done without the mouse | **> 80%** of operations reachable by keyboard |

S7 and S8 are the two that no competitor currently claims, and both are direct
consequences of architectural decisions rather than features that can be bolted on.

## 6. Product principles

1. **The photograph is the primary object.** Layouts serve photographs, not the reverse. A frame that cuts a face is a failed frame regardless of how balanced the page is.
2. **Automation must be legible.** Every generated layout can be explained: why these photos, why this arrangement, why this crop. Nothing happens for reasons the designer cannot see.
3. **Precision is not optional.** Millimetres, not pixels. A number the designer types is the number that prints.
4. **Speed is a feature with a number attached.** Budgets are asserted in CI. A regression is a build failure, not a support ticket.
5. **The file format outlives the application.** Documented, inspectable, text-first. A photographer's back catalogue is not hostage to our continued existence.
6. **Print correctness is a safety property.** Treated like data loss, not like a bug.

## 7. Strategic position

AuraAlbums is the design tool at the front of a pipeline whose back end already
exists. Auralense currently ingests album spreads as **rasterized PDF pages at
150 dpi, one PDF page treated as one complete spread**, for client proofing. That
ingest was built around files produced by some other application. AuraAlbums
produces them natively, which means the proofing bridge can carry structure —
spread indices, page boundaries, element identity — instead of flat images, and
client revision notes can come back addressed to the *element they refer to*
rather than to a picture of a page.

That round-trip is the differentiator no standalone album tool can match, and it
is why the proofing bridge ([J](J-API-ARCHITECTURE.md) §4) is specified now even
though it is built late.

## 8. Constraints

| Constraint | Source | Consequence |
|---|---|---|
| Qt 6, C++/QML | Decided | Bounds the UI, the canvas and the licensing posture |
| macOS + Windows, simultaneous | Decided | Every platform-divergent behaviour is a defect |
| Format-agnostic albums | Decided | Layout opinion lives in style profiles, not in the engine |
| On-device AI | Decided | Model size counts against installer size; no per-user inference cost |
| No RAW in v1 | Decided | Ingest handles five formats well rather than nine badly |
| No committed business model | Decided | Entitlement is an isolated module; no billing in this specification |
| LGPLv3-compliant Qt usage | [RESEARCH](RESEARCH-FINDINGS.md) §3 | Dynamic linking only; no QML AOT compiler; ship Qt source |
