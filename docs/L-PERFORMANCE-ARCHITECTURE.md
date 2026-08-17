# L — Performance Architecture

Sluggishness on large projects is an **OBSERVED** complaint about this product
category. It is treated here as a correctness property with numbers attached, not
as a quality to be pursued informally.

---

## 1. Budgets

Every one of these is asserted in CI on reference hardware. A regression fails
the build.

| # | Operation | Budget |
|---|---|---|
| B1 | Canvas pan/zoom, 20 frames/spread | **60 fps sustained**, no frame > 33 ms |
| B2 | Transform commit (drag release → painted) | < 16 ms |
| B3 | Layout candidate cycle (cache hit) | < 16 ms |
| B4 | Spread switch, 200-spread project | < 2 s cold, < 200 ms warm |
| B5 | Drop image → first paint | < 400 ms |
| B6 | Project open, 300 spreads / 3,000 assets | < 5 s to interactive |
| B7 | Ingest throughput, 24 MP JPEG | ≥ 12 images/s on 8 performance cores |
| B8 | Auto-build, 60 spreads from 400 images | < 20 s, progressive, cancellable |
| B9 | Export, 12×36″ spread at 300 dpi | ≤ 8 s per spread per worker |
| B10 | Peak RSS, `aura-app`, 3,000 assets imported | < 2.5 GB |
| B11 | Undo/redo of any single command | < 50 ms |
| B12 | Keystroke → visible response, any command | < 100 ms |

**Reference hardware** is stated explicitly so the numbers mean something:
Apple M-series, 8 performance cores, 16 GB; and an x86-64 equivalent, 8 cores,
16 GB, integrated graphics. Integrated graphics is deliberate — assuming a
discrete GPU would hide exactly the problems Windows users will report.

---

## 2. The three rules that produce these numbers

1. **Never load an original into the editor.** `aura-app` reads derivatives only ([J](J-API-ARCHITECTURE.md) §1.1). This single rule caps editor memory independently of the customer's file sizes — a 3,000-image project of 60 MB TIFFs costs the editor exactly as much as one of 4 MB JPEGs.
2. **Never do work on the keystroke that could have been done at import.** Inference, derivatives, and layout candidates are all import-time or idle-time work. Interaction is lookup.
3. **Never block the UI thread on I/O or decode.** Not "rarely". The document mutation path is synchronous and fast; everything else is queued.

---

## 3. Memory

| Consumer | Budget | Mechanism |
|---|---|---|
| Document | < 50 MB at 300 spreads | Plain structs; no per-element Qt objects |
| Texture cache | ≤ 40% VRAM, hard-capped 1.5 GB | LRU by spread distance from current |
| Proxy decode cache | ≤ 600 MB | LRU, count derived from budget ÷ mean size |
| Thumbnail cache | ≤ 200 MB | LRU |
| Command history | ≤ 200 MB | Deltas only; trimmed oldest-first by bytes |
| Catalog | < 100 MB at 3,000 assets | SQLite pages, memory-mapped |

Textures are keyed by spread distance, not recency: spreads ±2 from the current
one are resident, the rest release. This matches how designers actually
navigate — sequentially — better than pure LRU does.

**Backstop:** on a low-memory signal from the OS, caches are shed in order —
thumbnails, then proxies, then distant textures — before anything user-visible
degrades. The document, the command history and unsaved work are never evicted.

---

## 4. Virtualization

The asset browser and the spread filmstrip are virtualized: rows are created for
the visible window plus a small overscan, and recycled. A 3,000-image browser
holds a few dozen delegates. The spread grid view is virtualized identically.

**Qt-specific requirement.** QML delegates are expensive to instantiate. Delegate
recycling must be on, delegates must be shallow (no nested `Loader` chains in the
grid), and the image provider must be asynchronous. This is where naive QML
implementations lose their frame budget, so it is stated as a design constraint
rather than left to be discovered.

---

## 5. Concurrency

| Pool | Count | Rationale |
|---|---|---|
| `aura-ingest` processes | min(performance cores − 1, 6) | Diminishing returns past 6; leaves a core for the UI |
| Decode threads in `aura-app` | 2 | Derivative decode only; small and predictable |
| `aura-render` processes | derived from **RAM ÷ page-buffer size**, capped at cores − 1 | A 12×36″ page buffer is ~311 MB; core count alone would OOM |
| Scene-graph thread | 1, Qt-owned | Never blocked by application code |

Ingest is **niced below** the UI. A photographer who starts designing while
import continues must not feel the import. Priority is lowered explicitly on both
platforms, not left to the scheduler.

---

## 6. Startup

Budget B6 is met by not doing the obvious thing at startup:

- Open the catalog and read the document. Do **not** enumerate the filesystem.
- Render the current spread from cached thumbs immediately; upgrade to proxies as they load.
- Verify asset presence lazily and in the background; missing assets appear as badges as discovered, not as a blocking scan.
- Defer worker spawn until there is a job.

Cold open therefore costs a JSON parse and a SQLite open, both bounded and both
fast, regardless of whether the archive drive is a slow network volume.

---

## 7. Measurement

- **Frame timing** in debug and beta builds: per-frame scene-graph time with a HUD, plus a rolling p99.
- **Command timing** for every command; anything exceeding budget is logged with its label.
- **Structured traces** around ingest and export, per job.
- **CI benchmarks** on fixed synthetic projects (10 / 60 / 300 spreads; 100 / 1,000 / 3,000 assets) run on every merge, with results tracked over time.

**Regression policy.** A budget breach fails the build. Raising a budget is a
deliberate, reviewed decision recorded in this document with the reason — not
something that happens by a threshold quietly drifting upward, which is how
performance is actually lost in long-lived products.
