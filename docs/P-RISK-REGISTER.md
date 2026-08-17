# P — Risk Register

Ranked by **exposure** = likelihood × impact. Each risk states its trigger, its
mitigation, and the earliest point it can be retired — because a risk that cannot
be retired early is one that will be discovered late.

---

## R1 — Qt commercial licensing becomes compulsory or expensive
**Likelihood:** medium · **Impact:** high · **Exposure: highest**

**OBSERVED:** LGPLv3 use requires dynamic linking, publishing Qt's complete
corresponding source, and permitting the user to relink — including reverse
engineering. Fourteen modules are GPL-only, among them Qt Qml Compiler. The
small-business commercial tier is gated at ≤ €1M revenue, three licences, five
support tickets a year. **UNKNOWN:** standard commercial pricing, which is
quote-based and unpublished.

**Trigger:** revenue crosses the small-business threshold; or a needed capability
turns out to live only in a GPL-only module; or LGPL relink obligations prove
incompatible with macOS hardened-runtime library validation (see R2).

**Mitigation:** build LGPLv3-compliant from the first commit — dynamic linking,
no static Qt, no GPL-only modules, therefore **no QML ahead-of-time compilation**.
Maintain a written dependency inventory with per-module licence, checked in CI so
a GPL-only module entering the build fails the build. Obtain a written commercial
quote before committing to a business model, so the cost is a known input rather
than a surprise.

**Retire:** never fully. Review at every revenue milestone.

---

## R2 — LGPL dynamic linking versus macOS notarization
**Likelihood:** medium · **Impact:** high

Hardened runtime with library validation restricts loading libraries not signed
by the same team. LGPL requires the user be able to relink against their own Qt
build. These pull in opposite directions.

**Mitigation:** resolve this in the **first week of P10, and prototype it during
P0** — a signed, notarized, hardened-runtime app bundle with dynamically linked
Qt, plus published relink instructions that actually work. If library validation
must be disabled via entitlement, understand the security consequence and record
the decision.

**Retire:** when a notarized build with working relink instructions ships to a
test machine. This is cheap to test early and expensive to discover late.

---

## R3 — Auto-generated layouts look computed rather than designed
**Likelihood:** medium-high · **Impact:** high

The engine is original and unproven. Format-agnostic was chosen deliberately,
which removes built-in market opinion. Style profiles are the compensation, and
their default values are guesses.

**Mitigation:** calibrate scoring weights against at least ten real albums the
photographer already considers good, before release — the weights in
[I](I-LAYOUT-ENGINE.md) §3.4 are explicitly labelled unmeasured starting points.
Show candidates rather than applying blind. Make ranking explainable so designers
can tell us it is wrong. Ship the candidate strip, not just cycling.

**Retire:** when three designers who did not build the product produce albums
they would sell.

---

## R4 — `QPdfWriter` cannot produce conformant, colour-managed PDF/X
**Likelihood:** medium · **Impact:** medium-high

**OBSERVED:** Qt 6.8 added CMYK modes and `QPdfOutputIntent`. **UNKNOWN:**
whether per-image ICC embedding and PDF/X-3 conformance hold for raster-heavy
pages, which is our entire use case.

**Mitigation:** spike this in P5 **before** building the export UI. Fallback is a
direct PDF writer for our narrow needs — one image XObject per element, one
embedded output intent, no transparency groups — which is a well-understood
format and perhaps a week of work. Verify conformance with an external checker,
not by inspection.

**Retire:** at the end of the P5 spike.

---

## R5 — Cross-platform byte-identical export proves unattainable
**Likelihood:** low-medium · **Impact:** high

Everything in the pipeline must be deterministic: our resampler, LittleCMS, the
JPEG encoder, font rasterization, and floating-point rounding.

**Mitigation:** export never touches the GPU. `double` throughout with rounding
to device pixels at exactly one documented place. Pin encoder versions and
settings. Assert byte equality in CI from the first export commit, so divergence
is caught the day it appears. If a dependency proves non-deterministic across
platforms, replace it or pin its build flags.

**Fallback if genuinely impossible:** downgrade the guarantee to a tight
perceptual tolerance, state it publicly and honestly, and keep byte equality as
the target for geometry and text.

**Retire:** when the golden corpus passes byte-identical on both platforms in CI.

---

## R6 — Canvas misses the 60 fps budget in QML
**Likelihood:** medium · **Impact:** medium-high

QML delegate instantiation and naive `QQuickPaintedItem` use are the standard
causes of exactly the sluggishness **OBSERVED** as a complaint about this
category.

**Mitigation:** `QQuickPaintedItem` prohibited for canvas content; custom
scene-graph nodes only. Delegate recycling on, delegates shallow, image provider
asynchronous. Frame-time HUD in every debug build. Budgets enforced in CI from
P2 onward, never retrofitted.

**Retire:** when P2 exits with B1–B5 met on both reference machines, including
the integrated-graphics Windows box.

---

## R7 — Scope expands past what one engineer can finish
**Likelihood:** high · **Impact:** high

This is the largest risk by likelihood. The feature inventory is long, the
product category is mature, and every subsystem invites depth.

**Mitigation:** the M3 line in [O](O-ROADMAP.md) is the discipline — a printable
album from a manual design, with no layout engine, no AI and no proofing, is
already a product someone can use. Non-goals in [A](A-PRD.md) §4 are enforced in
review as firmly as the goals. Each sub-project gets its own spec and plan, so
scope is re-decided at each boundary rather than assumed at the start.

**Retire:** never. This is managed, not solved.

---

## R8 — HEIC and PSD support prove awkward
**Likelihood:** medium · **Impact:** low-medium

Qt ships no PSD reader, and HEIF requires libheif wired in — it is not in a
default Qt build. HEIC additionally carries patent-licensing considerations for
commercial distribution.

**Mitigation:** confirm both in P1, early. Flat-PSD reading is a narrow,
well-documented subset (composite layer only) and can be written or vendored. If
HEIC licensing proves onerous, ship without it and say so plainly — it is the
least-used of the five formats in professional export workflows.

**Retire:** at the end of P1.

---

## R9 — Auralense bridge requires changes we do not control alone
**Likelihood:** medium · **Impact:** low-medium

The structured publish endpoint does not exist yet; Auralense currently ingests
rasterized PDFs.

**Mitigation:** the PDF fallback path is specified as a first-class route, not a
degraded one. AuraAlbums remains fully useful with no Auralense at all. P9 is
scheduled last precisely because it depends on another codebase.

**Retire:** when the structured endpoint ships on the Auralense side.

---

## R10 — Solo-maintainer concentration
**Likelihood:** high · **Impact:** medium

C++/QML has a much smaller contractor pool than TypeScript, and this codebase
will be substantial.

**Mitigation:** the strict layering in [J](J-API-ARCHITECTURE.md) §5 means
`core/` is plain C++ testable in isolation — the part hardest to replace is also
the part easiest to hand over. Documentation is written as the code is written,
not afterwards. Every architectural decision that was close is recorded with its
reasoning, so a future maintainer inherits the arguments and not only the
conclusions.

**Retire:** never. Reduced by documentation discipline.
