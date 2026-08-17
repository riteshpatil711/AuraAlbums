# J — API and Process Architecture

All **RECOMMENDED**.

---

## 1. Process topology (T3)

Boundaries are drawn around **untrusted input** and **long jobs**, not around
modules.

```
aura-app      UI · document · commands · canvas.
              Reads ONLY derivatives we generated. Never opens a customer original.
              Single process; thread pools for I/O.

aura-ingest   The untrusted-input boundary.
              Decodes originals, builds derivatives, reads EXIF, runs ONNX inference.
              N instances. Crash-isolated, restartable, resumable.

aura-render   The long-job boundary.
              Reads originals at full resolution, deterministic software raster,
              writes JPEG/TIFF/PDF. N instances. Headless — no display, no GPU.
```

### 1.1 The key property

After import, `aura-app` reads only files we wrote ourselves, in one format, with
known dimensions. Every malformed file a customer owns is handled by
`aura-ingest`, which is designed to die and be restarted. **The editor cannot be
killed by a corrupt original because it never opens one.**

A segfault in an image decoder cannot be caught in a worker thread, so thread
pools do not mitigate this. A process boundary does. That is the entire
justification, and it is why the boundary sits exactly here and nowhere else.

### 1.2 Why decode is not further isolated

Interactive decode of *derivatives* is on the hot path feeding the canvas. A
process boundary there costs a copy or forces shared-memory plumbing where
latency matters most, in exchange for isolating input we generated and therefore
already trust. Not worth it.

### 1.3 Why inference is not its own process

Face detection, saliency, quality and perceptual hashing are computed **once per
image, at import**. They are catalog columns, not a live service. Putting them in
`aura-ingest` places them where the decoded pixels already are, with no extra
copy and no extra binary.

---

## 2. Inter-process contract

### 2.1 The job queue is the IPC

There is no bespoke protocol. Workers lease rows from `job` in `catalog.sqlite`
([G](G-STORAGE-MODEL.md) §2.1):

```
claim     UPDATE job SET state='leased', lease_owner=?, lease_expires=now+30s
          WHERE id = (SELECT id FROM job WHERE state='pending'
                      AND due_at <= now ORDER BY priority, id LIMIT 1)
          RETURNING *;
heartbeat UPDATE job SET lease_expires = now+30s WHERE id=? AND lease_owner=?;
complete  UPDATE job SET state='done' WHERE id=? AND lease_owner=?;
reclaim   UPDATE job SET state='pending', attempts=attempts+1
          WHERE state='leased' AND lease_expires < now;
```

Properties this buys: crash safety by construction (a dead worker's lease simply
expires), resumability across app restarts (the queue is on disk), natural
back-pressure (queue length is the signal), and observability (the queue is a
table you can query while debugging).

Retry policy: three attempts with exponential backoff, then `failed` with
`last_error` recorded and the asset marked `bad`. A file that crashes a worker
three times is quarantined, reported to the user by name, and never retried
automatically.

### 2.2 Job kinds

| Kind | Producer | Worker | Payload |
|---|---|---|---|
| `ingest.scan` | app | ingest | folder path, recursion flag |
| `ingest.asset` | ingest | ingest | asset id |
| `ingest.derivative` | app, ingest | ingest | asset id, tier |
| `ingest.infer` | ingest | ingest | asset id, model version |
| `render.spread` | app | render | album id, spread id, preset, destination |
| `render.verify` | render | render | written file path |

### 2.3 Control channel

The queue carries work; a small local channel carries only lifecycle: spawn,
graceful shutdown, cancel-job, and version handshake. Implemented over a local
socket with a length-prefixed JSON frame.

**Version handshake is mandatory.** A worker binary reports its version and its
supported catalog schema on connect. A mismatch is a hard refusal with a clear
message — a stale helper left over from a previous install must never operate on
a newer catalog. This is the failure mode that multi-binary applications
discover in production, so it is designed in rather than discovered.

### 2.4 Lifecycle

`aura-app` owns worker lifetime: spawns on demand, scales to a computed count
([L](L-PERFORMANCE-ARCHITECTURE.md) §5), reaps on idle timeout, and kills on
exit. Orphan cleanup on startup: any worker process whose parent pid is gone and
whose lease has expired is terminated. Workers self-terminate if their parent
disappears, as a second line of defence.

---

## 3. Lab specification format

**Data, not code.** A new lab must never require a product release — this is a
firm architectural boundary, not a convenience.

```json
{
  "schema": "auraLabSpec/1",
  "labId": "example-lab",
  "labName": "Example Album Co.",
  "specVersion": "2026.1",
  "products": [{
    "id": "flush-12x12",
    "name": "12×12 Flush Mount",
    "pageWidthMm": 304.8, "pageHeightMm": 304.8,
    "facing": true,
    "bleedMm":    { "top": 3.175, "right": 3.175, "bottom": 3.175, "left": 0 },
    "safeAreaMm": { "top": 6.35,  "right": 6.35,  "bottom": 6.35,  "left": 6.35 },
    "gutterBandMm": 12.7,
    "spine": { "mode": "formula", "mmPerPage": 0.35, "baseMm": 4.0 },
    "pageCount": { "min": 20, "max": 100, "increment": 2 },
    "export": {
      "format": "jpeg", "dpi": 300, "quality": 92,
      "colourProfile": "sRGB IEC61966-2.1",
      "includeBleed": true, "unit": "spread",
      "naming": "{order}_{spreadIndex:02}.jpg"
    },
    "notes": "Cover supplied separately."
  }]
}
```

Values above are **illustrative and fictional** — a schema demonstration, not a
real lab's specification. Real specs are entered by the user or supplied by the
lab. Bundled specs will be included only where a lab publishes them or grants
permission.

Specs are versioned. A project records `labId` and `specVersion`; if a newer
spec is installed, the user is told what changed and chooses whether to migrate.
A lab silently changing its bleed and our silently adopting it is a reprint.

Custom specs are authored in-product, validated against a test export, and
exportable as a file a studio can share.

---

## 4. Auralense proofing bridge

The integration that no standalone album tool can match, because it is the same
owner on both ends.

**Current state, OBSERVED** from `auralense/ANTIGRAVITY_ALBUM_PROOFING_BRIEF_V2.md`:
Auralense ingests album spreads by rasterizing uploaded PDF pages at 150 dpi and
treats **one PDF page as one complete spread**, with an `is_spread` flag and
aspect-based detection distinguishing full-spread PDFs from per-page images. It
serves a dedicated `proof` derivative at a fixed 1600 px width with height
derived from true aspect, deliberately below print resolution.

**The opportunity.** Because AuraAlbums produces those spreads natively, the
bridge can carry **structure** rather than flat images:

```
POST /api/albums/{id}/rounds
{
  "source": "auraalbums",
  "projectId": "...", "albumId": "...", "round": 3,
  "spec": { "pageWidthMm": ..., "facing": true, "gutterBandMm": ... },
  "spreads": [{
    "index": 4, "spreadId": "uuid",
    "isSpread": true,
    "elements": [{ "elementId": "uuid", "kind": "image",
                   "rectNorm": [0.05,0.08,0.42,0.60],
                   "assetFilename": "IMG_4821.jpg" }],
    "proofImage": "<1600px-wide JPEG, height = round(1600/aspect)>"
  }]
}
```

Consequences:

1. **Comments anchor to elements, not to pages.** A client clicking a photograph produces a comment carrying `elementId`, which the editor resolves to a selection ([C](C-USER-JOURNEYS.md) J2). "Page 12 looks off" becomes "this photograph, here".
2. **`isSpread` is asserted, not inferred.** Auralense currently detects it from aspect ratio; we state it, eliminating a whole class of misrendering.
3. **The proofing derivative is produced by `aura-render`** at exactly the 1600 px contract Auralense already specifies — no server-side rasterization, no 150 dpi PDF round-trip, no quality loss.
4. **Round tracking is native.** Version and round numbers come from the project's version history.

**Compatibility requirement.** The bridge must degrade to the existing PDF upload
path when the structured endpoint is unavailable, and Auralense must keep
accepting PDFs from other software. This integration is a fast path, never a
lock-in.

**Boundary.** AuraAlbums holds no Auralense credentials beyond a scoped API
token stored in the OS keychain, sends no face vectors, no identity data and no
original-resolution imagery — consistent with the Auralense egress principle
that face data never leaves controlled infrastructure ([M](M-SECURITY-MODEL.md) §3).

---

## 5. Internal module boundaries

```
core/     document · commands · layout engine · preflight · geometry   Qt Core only
imaging/  decode · derivatives · resample · colour (LittleCMS)          no Qt Quick
render/   deterministic rasterizer · encoders · PDF writer              QtGui only
catalog/  SQLite access · job queue · migrations                        Qt Core + sqlite
infer/    ONNX Runtime wrappers · model versioning                      no Qt
app/      QML UI · canvas item · panels · shortcuts                     the only Qt Quick layer
```

Enforced by the build system: `core/` must compile and its tests must run with no
display server and no GUI libraries linked. If a rule ever needs `QQuickItem` to
evaluate, it is in the wrong layer, and CI will say so.
