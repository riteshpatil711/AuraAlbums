# Q — Unknowns

Recorded rather than guessed. Each states how it gets resolved and what depends
on it. Nothing here is filled in with an invention.

---

## 1. About the reference product — deliberately not determined

These remain **UNKNOWN** and nothing in this specification depends on them. They
are listed for completeness, and we do not intend to resolve them: doing so
would require access we will not seek.

| Unknown | Why it stays unknown |
|---|---|
| Layout algorithm and scoring criteria | Not publicly documented; determining it would require reverse engineering |
| Template geometry and library contents | Proprietary assets |
| Project file format and data model | Proprietary |
| Lab-specification database contents | Proprietary; ours are user-authored or lab-supplied |
| Export DPI options, naming rules, page-vs-spread behaviour | Not in public documentation ([RESEARCH](RESEARCH-FINDINGS.md) §1.1) |
| Whether crop, opacity and border controls exist as marketing implies | The features page and the help article disagree in emphasis; we did not resolve it |

Our corresponding designs are original and marked **RECOMMENDED** throughout.

---

## 2. Technical unknowns requiring a spike

| # | Question | Resolved by | Blocks | Fallback |
|---|---|---|---|---|
| U1 | Does `QPdfWriter` produce conformant PDF/X-3 with per-image ICC profiles on raster-heavy pages? | P5 spike, verified with an external conformance checker | Export PDF path | Direct PDF writer (~1 week) |
| U2 | Can a notarized, hardened-runtime macOS bundle satisfy LGPL relink obligations? | Prototype during P0, resolved first week of P10 | Distribution | Disable library validation via entitlement, with the security cost recorded |
| U3 | Is byte-identical export across macOS and Windows achievable through our full dependency chain? | CI assertion from the first export commit | The S7 guarantee | Downgrade to a stated perceptual tolerance, publicly and honestly |
| U4 | Does a QML canvas with custom scene-graph nodes hold 60 fps on integrated Windows graphics? | P2, on the reference Windows machine | Budget B1 | Reduce texture resolution at low zoom; simplify overlay rendering |
| U5 | What HEIC patent-licensing obligations attach to commercial desktop distribution? | Legal review before P1 exit | HEIC support | Ship without HEIC and say so |
| U6 | Which flat-PSD variants must actually be read? | Sample real photographer files during P1 | PSD support | Composite layer only; reject others with a clear message |
| U7 | Are the layout scoring weights right? | Calibration against ≥ 10 real albums during P4 | Layout quality | Style profiles let users override; ranking is explainable |
| U8 | Does 2560 px proxy resolution satisfy designers judging crop on a 5K display? | User testing during P2 | Cache budget in [G](G-STORAGE-MODEL.md) §3 | Configurable tier; higher proxy at higher cache cost |
| U9 | Do accelerated ONNX providers match the CPU reference within tolerance? | CI during P8 | Cross-platform crop determinism | Force CPU inference where they diverge |

---

## 3. Product unknowns requiring evidence

| # | Question | How it gets answered |
|---|---|---|
| U10 | Do photographers want reflow-to-another-size enough to justify its cost? | It is the justification for millimetre geometry, which we want regardless. Validate demand during P4 before building the UI around it |
| U11 | Is the page or the spread the layout unit designers think in? | **INFERRED** as the page from the reference product's separate left/right cycling keys. Confirm with designers during P4 |
| U12 | How many layout candidates is useful before it becomes noise? | Twelve is a **RECOMMENDED** starting point. Instrument and observe during beta |
| U13 | Which labs matter most to the initial customer base? | Determines which specs ship bundled and which get physical print verification first |
| U14 | Do studios want shared style profiles across machines? | Affects whether profiles need a sync story at all |

---

## 4. Deferred decisions

Deliberately not decided now, with the point at which they must be.

| Decision | Must be decided by | Note |
|---|---|---|
| Business model | Before P10 exit | Entitlement is architected model-agnostic ([M](M-SECURITY-MODEL.md) §4); nothing above it depends on the answer |
| Qt commercial licence vs LGPL | Before first paid release | Build LGPL-compliant meanwhile so the option stays open |
| Bundled template library contents | P4 | Must be entirely original work |
| Which labs ship as built-in specs | P3 | Only where published or permitted |
| Localisation target languages | Post-v1 | Strings externalised from day one so the option survives |
| Windows installer technology | P10 | Per-user, no elevation, is the requirement |

---

## 5. Assumptions that would change the design if wrong

Stated explicitly, because unexamined assumptions are what make specifications
fail quietly.

1. **Photographers design albums from exported JPEGs, not RAW.** If wrong, the ingest pipeline needs a RAW decoder and the no-RAW decision in [A](A-PRD.md) §4 must be revisited. Evidence: the reference product's stated deference to Lightroom and Photoshop for editing.
2. **A single designer works on a project at a time.** If studios need concurrent editing, the command model supports it later — but the storage model would need real work.
3. **Albums are ≤ 300 spreads and ≤ 3,000 assets per project.** Budgets are set here. An order of magnitude more would change the caching strategy.
4. **Labs accept ICC-tagged RGB.** If a target lab demands pre-separated CMYK, PDF/X-1a export moves from IMPORTANT to CORE.
5. **The photographer's machine has ≥ 16 GB RAM.** Below that, `aura-render` worker counts drop and large-format export becomes serial. Should be verified against the actual customer base rather than assumed.
