# M — Security and Privacy Model

A desktop application processing a photographer's unpublished client work, held
under contract, on machines we do not control.

---

## 1. Threat model

**In scope:**
- Malformed or hostile image files causing crashes or code execution in a decoder.
- Malicious or malformed project bundles, lab-spec files, style profiles or template files received from another user.
- Data loss through crash, power failure, disk-full, or partial writes.
- Unintended egress of client imagery or metadata.
- Credential exposure for the Auralense bridge.
- Supply-chain compromise of bundled third-party libraries.

**Out of scope, stated so the boundary is deliberate:**
- A compromised host OS or a local attacker with the user's privileges.
- DRM-grade protection of the application binary against a determined attacker. Entitlement is a business control, not a security boundary, and pretending otherwise produces hostile software that punishes legitimate users.

---

## 2. Trust boundaries

| Boundary | Untrusted input | Containment |
|---|---|---|
| Original image files | Yes — arbitrary bytes from cameras, cards, clients | Decoded **only** in `aura-ingest` and `aura-render`, both restartable |
| Derivatives | No — we wrote them | Read directly by `aura-app` |
| Project bundle | Yes if received from another user | Schema-validated; invariants checked; no code, no macros, no expressions |
| Lab spec / style profile / template files | Yes — designed to be shared | Strict schema validation; numeric ranges bounded; **pure data, never executable** |
| Fonts | Yes — arbitrary files | Parsed by the platform font stack; failures isolated to text layout |
| Auralense API responses | Yes | Schema-validated; comment text is never interpreted as markup or commands |

**The rule:** no file format we read may contain anything executable or
expression-like. Lab specs use fixed formula *identifiers* with numeric
parameters (`{"mode": "formula", "mmPerPage": 0.35}`), never an expression
string. A shareable file format with an expression evaluator is a remote code
execution vector waiting to be found.

Decoders (libjpeg-turbo, libpng, libheif, libtiff, the PSD reader) are fuzzed in
CI ([N](N-TESTING-STRATEGY.md) §6), and hard limits are enforced before decode:
maximum dimensions, maximum decompressed size, and a per-file timeout. A decode
bomb fails one job, not the application.

---

## 3. Privacy and egress

**Default: nothing leaves the machine.** The application performs no network I/O
at all except for three explicitly user-initiated or user-consented actions:

| Action | Data sent | Consent |
|---|---|---|
| Update check | App version, OS, architecture. No project data, no identifiers beyond an install id | On by default, disableable |
| Auralense publish | Proof-resolution spreads (1600 px), spread/element structure, filenames | Explicit, per publish |
| Crash report | Stack, versions, OS. **No file paths, no filenames, no image data, no document content** | Opt-in, off by default |

**Absolute constraints, no exception at any product tier:**
- All inference is local. No image, derivative, embedding or image-derived metadata is transmitted for AI processing.
- No face embeddings are computed or stored at all ([K](K-AI-ARCHITECTURE.md) §1).
- No filenames, EXIF, client names or project metadata in telemetry or logs shipped off-device.
- No analytics on document content — not "what layouts are popular", not "how many photos per spread".

Local logs may contain file paths, because they are diagnostic and local. Any log
attached to a crash report is redacted first, and the user sees exactly what will
be sent before it is sent.

**Auralense credentials** are a scoped API token in the OS keychain (Keychain on
macOS, DPAPI-backed credential store on Windows). Never in the project bundle,
never in preferences files, never in logs. Revocable from Auralense without
touching the desktop app.

---

## 4. Entitlement

Per the decision to keep the business model open, entitlement is an isolated
module with a narrow interface and **no billing implementation in this
specification**.

```
Entitlement
  status()        : Active | Trial(daysLeft) | Expired | Unlicensed | Indeterminate
  features()      : set of capability flags
  refresh()       : may use network; must not block the UI
```

Requirements on the module:

1. **The core never imports it.** Document model, layout engine, rendering and export have no entitlement dependency. This is what keeps the commercial model genuinely deferred rather than nominally deferred.
2. **Offline-tolerant.** `Indeterminate` — no network to verify — grants full function for a generous grace period. A photographer at a venue with no signal must be able to work.
3. **Degradation never destroys.** Expiry may restrict export or new projects. It must never make existing projects unopenable, unreadable or un-exportable-to-proof. The customer's work is theirs unconditionally.
4. **Model-agnostic.** The interface admits perpetual licences, subscriptions, trials, studio seats and paid add-ons without altering anything above it.
5. **A licence is never retroactively converted.** Whatever a customer was sold is what they keep. This is recorded here as an engineering constraint because it is the **OBSERVED** reputational failure in this category, and constraints in code outlast intentions in meetings.

---

## 5. Platform integration

**macOS:** hardened runtime, notarized, sandboxed where the file-access model
allows; security-scoped bookmarks for user-granted folder access so archive
volumes reconnect without re-prompting.

**Windows:** Authenticode signing, no elevation required at any point, per-user
install by default.

**Both:** signed updates with signature verification before application; no
silent installation of anything the user did not accept.

**LGPLv3 consequence** ([RESEARCH](RESEARCH-FINDINGS.md) §3): Qt is dynamically
linked, its complete corresponding source is published for each release, and
relink instructions are shipped. This constrains macOS packaging — the app bundle
must permit library replacement — and must be validated against notarization and
hardened-runtime library-validation requirements early, not at release. Tracked
as **R2** in [P](P-RISK-REGISTER.md).

---

## 6. Supply chain

Dependencies are pinned by exact version and content hash, vendored or fetched
reproducibly, and reviewed on update. An SBOM is generated per release. Licences
of every dependency are recorded and checked automatically — a GPL-only Qt module
entering the build must fail CI, not be discovered by a customer's lawyer.

Third-party surface is kept deliberately small: Qt, LittleCMS, libjpeg-turbo,
libpng, libtiff, libheif, HarfBuzz, ONNX Runtime, SQLite. Every addition beyond
this list is an explicit decision with a stated reason.
