# G — Storage, Autosave and Recovery

All **RECOMMENDED**.

---

## 1. Project bundle

A directory, not an opaque file. On macOS it is presented as a package.

```
Wedding — Priya & Rahul.auraproj/
├─ project.json          document; JSON, pretty-printed, stable key order
├─ catalog.sqlite        assets, derivatives, inference results, job queue
├─ derivatives/          content-addressed cache
│  └─ ab/cd/abcd…-proxy.jpg
├─ history/
│  ├─ snapshot-000042.json
│  └─ journal-000042.log
├─ versions/             user-created named snapshots
├─ fonts/                embedded font subsets for reopening fidelity
└─ manifest.json         schema versions, app version, integrity hashes
```

**Why a directory.** It diffs in version control, syncs incrementally through
Dropbox and iCloud rather than re-uploading gigabytes on every save, survives
partial corruption (a damaged derivative is regenerable; a damaged monolithic
binary is not), and can be inspected by a human when something goes wrong.
**Why JSON.** A photographer's back catalogue must be readable in ten years by
software we did not write. Size is not a concern: a 300-spread album is a few MB
of JSON, and it compresses to a fraction of that.

**Originals are never copied into the bundle.** They are referenced by
`(volumeUuid, relativePath, fileSize, mtime, contentHashPrefix)`, which is what
makes relink reliable across renamed drives and moved folders.

---

## 2. Catalog schema

SQLite, WAL mode. Abridged to the load-bearing parts.

```sql
asset(
  id TEXT PRIMARY KEY,          -- uuid7
  volume_uuid TEXT, rel_path TEXT,
  filename TEXT, ext TEXT,
  bytes INTEGER, mtime INTEGER, hash_prefix TEXT,
  pixel_w INTEGER, pixel_h INTEGER, orientation INTEGER,
  capture_time INTEGER, camera TEXT, lens TEXT,
  colour_profile TEXT,
  state TEXT,                   -- ok | offline | missing | bad
  rating INTEGER, colour_label TEXT, flagged INTEGER,
  UNIQUE(volume_uuid, rel_path)
);

derivative(asset_id, tier, path, w, h, built_at,
           PRIMARY KEY(asset_id, tier));   -- tier: thumb | proxy

inference(asset_id PRIMARY KEY, model_version TEXT,
          faces_json TEXT,       -- boxes + landmarks, no identity vectors
          saliency_json TEXT, quality REAL, sharpness REAL,
          phash BLOB, computed_at INTEGER);

job(id INTEGER PRIMARY KEY, kind TEXT, payload TEXT,
    state TEXT,                  -- pending | leased | done | failed
    priority INTEGER, due_at INTEGER,
    lease_owner TEXT, lease_expires INTEGER,
    attempts INTEGER, last_error TEXT);

usage(asset_id, album_id, element_id, PRIMARY KEY(asset_id, element_id));
```

`usage` is maintained by the command dispatcher and is what makes the
used/unused filter and the duplicate-in-album preflight check O(1) rather than a
full document walk.

### 2.1 The job queue is the IPC

`aura-ingest` and `aura-render` workers **lease** rows from `job`: claim by
setting `lease_owner` and `lease_expires` in a transaction, heartbeat while
working, and release on completion. An expired lease is reclaimed by another
worker. Progress is a row update the UI observes.

Consequences: no bespoke IPC protocol; crash-safety by construction, since a
dead worker's lease simply expires; resumability across an app restart, since the
queue is on disk; and back-pressure for free, since the queue length *is* the
back-pressure signal.

This is deliberately the same pattern as the Auralense standard — *work is leased
from a `dueAt` queue, not swept by cron* — so the two products stay
architecturally consistent.

---

## 3. Derivatives

| Tier | Long edge | Purpose | Format |
|---|---|---|---|
| `thumb` | 512 px | Browser grid, filmstrip | JPEG q80, 4:2:0 |
| `proxy` | 2560 px | Canvas rendering at every practical zoom | JPEG q90, 4:4:4 |
| — | original | Export only | as-is |

Content-addressed by `hash(assetId + mtime + tier + modelVersion)`, so an
externally edited file regenerates automatically and a rolled-back edit reuses
the old derivative.

**Why 2560 and not 1600.** A 12×36″ spread at 100% zoom on a 5K display shows
roughly 2,800 px across the long edge of a full-bleed image. A proxy below that
means the designer judges sharpness and crop on a blurred image — the **OBSERVED**
"poor image preview" complaint about the category. 2560 covers the realistic
worst case at a cost of ~600 KB per image; 3,000 images is ~1.8 GB, which is
budgeted and evictable.

The cache is LRU-evictable with a user-set ceiling, lives outside the bundle by
default (a per-user cache directory) with a bundle-local option for archiving,
and is always regenerable — losing it costs time, never data.

---

## 4. Save, autosave, recovery

### 4.1 Durability

Every write is: write to `.tmp` in the same directory → `fsync` the file →
atomic `rename` → `fsync` the directory. Never edit in place. A power loss can
therefore leave the previous good file or the new good file, never a half file.

### 4.2 Autosave

- Every applied command appends a compact record to `journal-NNNNNN.log`, flushed at most **2 seconds** behind the user (satisfying success criterion S6).
- Every **50 commands or 5 minutes**, a full `snapshot-NNNNNN.json` is written and older journals are retired.
- `manifest.json` records the current snapshot and journal, written last, so it is only ever updated after both exist.

### 4.3 Explicit save

Writes `project.json` from the in-memory document, then truncates the journal.
"Save" is therefore a checkpoint rather than the only thing standing between the
user and lost work — which is the point.

### 4.4 Recovery

On open, if the journal is non-empty or the process did not shut down cleanly:
load the newest snapshot, replay the journal, restore the active spread and
selection, and show a single non-blocking notice stating what was recovered.

**No version-choice dialogue.** The newest consistent state is always the right
answer, and asking the user transfers our uncertainty to someone with less
information. If replay fails partway, we stop at the last good command, keep the
unreplayable tail in `history/quarantine/`, and say so precisely.

### 4.5 Versions

User-created named snapshots, and an automatic one before any irreversible bulk
operation (auto-build over existing work, album size change, reflow). Stored as
full documents — a 300-spread album is a few MB, and delta-compressing them would
trade real robustness for storage nobody is short of.

---

## 5. Integrity

`manifest.json` carries a hash of `project.json` and the schema versions of both
the document and the catalog. On open we verify the hash, verify the catalog
opens and passes `PRAGMA quick_check`, and verify document invariants
([F](F-DOCUMENT-MODEL.md) §6).

Failure ladder, in order: use the newest snapshot → rebuild the catalog from
`project.json` plus a filesystem rescan (derivatives and inference are
recomputable, so nothing is lost but time) → open read-only and export a rescue
copy. **At no point is the user told the project is unopenable while any of these
remain untried.**

---

## 6. Portability

The bundle moves between macOS and Windows unchanged. Paths are stored
POSIX-style with a volume identifier; the platform layer resolves them.
Line endings, JSON key order and float formatting (17 significant digits,
round-trip exact) are normalized so a project saved on one OS is byte-identical
to the same project saved on the other. That property is asserted in CI, because
it is the only way it stays true.
