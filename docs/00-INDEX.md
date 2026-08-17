# AuraAlbums — Specification Set

Professional album-design platform for wedding and event photographers.
Original product, original implementation. Reference products were studied as
**black-box functional research only** — public product pages, public help
documentation, public release notes, public reviews, and public print-lab
specifications. No proprietary source, assets, templates, branding or protected
artwork was accessed or reproduced.

**Status:** specification phase, awaiting approval. No implementation code exists.
**Date:** 2026-08-17

---

## Labelling convention

Every substantive claim in these documents carries one of four labels:

| Label | Meaning |
|---|---|
| **OBSERVED** | Directly evidenced in a cited public source. Quotable. |
| **INFERRED** | A reasoned deduction from observed evidence. Could be wrong. |
| **RECOMMENDED** | Our own design decision. Owes nothing to any reference product. |
| **UNKNOWN** | Not legitimately determinable. Never filled in with a guess. |

Unlabelled prose is structural or definitional.

---

## Locked decisions

These were decided before the documents were written and are not open in this pass.

| Decision | Value |
|---|---|
| Product shape | Standalone desktop application; publishes to Auralense for proofing |
| Audience | Commercial product sold to photographers |
| Album conventions | Format-agnostic; opinion supplied by swappable **style profiles** |
| Platforms | macOS and Windows, released together |
| Image sources | JPEG, PNG, HEIC, TIFF, flattened PSD. **No RAW** in v1 |
| AI | On-device models, in v1 |
| Framework | **Qt 6, C++/QML end to end** |
| Process topology | **T3** — `aura-app` / `aura-ingest` / `aura-render` |
| Business model | **Undecided by design.** Entitlement is decoupled; no billing specified |

---

## Documents

| | Document | Covers |
|---|---|---|
| — | [RESEARCH-FINDINGS](RESEARCH-FINDINGS.md) | Black-box research, labelled, with sources |
| A | [PRD](A-PRD.md) | Problem, users, goals, non-goals, success criteria |
| B | [FEATURE-INVENTORY](B-FEATURE-INVENTORY.md) | Exhaustive capability inventory with priority classes |
| C | [USER-JOURNEYS](C-USER-JOURNEYS.md) | End-to-end journeys with friction budgets |
| D | [SCREEN-MAP](D-SCREEN-MAP.md) | Every screen, panel and state |
| E | [INTERACTION-SPEC](E-INTERACTION-SPEC.md) | Direct manipulation, keyboard model, feedback rules |
| F | [DOCUMENT-MODEL](F-DOCUMENT-MODEL.md) | Entities, geometry, transforms, command/history |
| G | [STORAGE-MODEL](G-STORAGE-MODEL.md) | Project bundle, catalog schema, autosave, recovery |
| H | [RENDERING-ARCHITECTURE](H-RENDERING-ARCHITECTURE.md) | Preview path, export path, colour, resampling |
| I | [LAYOUT-ENGINE](I-LAYOUT-ENGINE.md) | Template grammar, generation, scoring, style profiles |
| J | [API-ARCHITECTURE](J-API-ARCHITECTURE.md) | Process contracts, lab-spec format, Auralense bridge |
| K | [AI-ARCHITECTURE](K-AI-ARCHITECTURE.md) | Models, governance, user control, failure handling |
| L | [PERFORMANCE-ARCHITECTURE](L-PERFORMANCE-ARCHITECTURE.md) | Budgets, caching, memory, concurrency |
| M | [SECURITY-MODEL](M-SECURITY-MODEL.md) | Trust boundaries, entitlement, privacy, supply chain |
| N | [TESTING-STRATEGY](N-TESTING-STRATEGY.md) | Unit, golden-image, property, soak, print verification |
| O | [ROADMAP](O-ROADMAP.md) | Sub-projects, dependency order, milestones |
| P | [RISK-REGISTER](P-RISK-REGISTER.md) | Ranked risks with mitigations and owners |
| Q | [UNKNOWNS](Q-UNKNOWNS.md) | Open questions and how each gets resolved |
| — | [COMPETITIVE-MATRIX](COMPETITIVE-MATRIX.md) | Reference capability vs ours vs our improvement |
| — | [DESIGN-SYSTEM](DESIGN-SYSTEM.md) | Original visual language and component inventory |
| — | [ANTIGRAVITY-ROADMAP](ANTIGRAVITY-ROADMAP.md) | Execution brief: task-by-task build order, evidence contract, daily logging protocol |

---

## Reading order

Reviewing for **product correctness**: A → B → C → D → E → COMPETITIVE-MATRIX.
Reviewing for **engineering soundness**: F → G → H → I → L → J → N.
Reviewing for **whether this is buildable**: O → P → Q.
