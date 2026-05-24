# Verification evidence bundles by criticality (v0)

## Purpose

Before any command executes, the runtime must assemble a **minimum machine-verifiable evidence bundle**. This prevents “interpreted but under-verified” execution when NLP, partial network outages, or degraded identity stacks tempt the stack to cut corners.

Evidence is **checklist-based**: each class below lists required artifacts. Higher classes include all lower-class requirements.

## Bundle container

Attach to the command envelope before dispatch:

- `evidence.bundle_id`
- `evidence.policy_revision_id` (the ruleset used to decide requirements)
- `evidence.items[]` each with typed payload and producer id (service or device)

## Class requirements

Aligned with base criticality in `../authority/authorization.md`.

### C0 — informational

Required:

- **source device id** and network address
- **session id** (or anonymous read token where policy allows)
- **target address expression** after syntactic validation

### C1 — routine operational

Required (C0 plus):

- **actor identity reference** meeting policy minimum for C1 on this interface
- **policy allow** outcome with rule ids
- **target resolution proof** (registry lookup succeeded or wildcard expansion bounded)

### C2 — high-risk operational

Required (C1 plus):

- **identity assurance snapshot** meeting the elevated threshold for C2 on this pathway (multi-signal where mandated)
- **safety envelope evaluation** record (limits, interlocks, lockouts consulted)
- **parameter validation receipt** (schema, range, unit normalization)
- **blast-radius** classification when command spans multiple sections (even if still “operational”)

### C3 — critical safety or security

Required (C2 plus):

- **override and co-approval artifacts** when policy demands them (see `../authority/overrides-and-lockouts.md`)
- **independent corroboration** for commands whose failure mode is ship-wide or irreversible (for example second console acknowledge, supervisor path, or cryptographic team token)
- **audit pre-write token** proving the intent is captured before irreversible actuators arm
- **degraded-mode gating** check against `../operations/degraded-modes.md` and `../operations/m3-survival-matrix.md` where applicable

## Degraded operation

In M2/M3, some evidence items may be satisfied by **cached policy** or **local quorum** per `../authority/overrides-and-lockouts.md`. The bundle must still list **which substitutes** were used and why; “evidence waived” without a coded reason is invalid for C2 and C3.

## Failure posture

If any required item is missing or stale:

- **C0–C1**: fail closed to read-only or safe noop as policy defines
- **C2–C3**: hard deny with explicit missing-evidence codes; never degrade silently to execution

## Implementation note

Treat the checklist as data-driven: ship class and mission profile may add items, but should not remove C2/C3 minima without a formal policy revision bump.

**C2+ sensor-dependent commands** may require **`evidence.sensor_context`** slices per `../../systems/groups/sensors/sensor-retention-replay-evidence-and-fleet-tracks.md`.
