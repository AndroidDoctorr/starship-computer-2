# Sensor schema registry (v0)

## Purpose

Answer **Q-048**: the **versioned schema registry** for observations, products, and tracks—namespaces, compatibility rules, and **serialization** posture on wire vs in sim.

Defers per-field protobuf/JSON schemas to data files; this page fixes **evolution policy** and **naming** so codegen, modding, and multiplayer share one contract style.

Depends on retention and bundle shapes in `sensor-retention-replay-evidence-and-fleet-tracks.md` for hash-stable normalization rules.

---

## Registry object model

Central registry document (ship-local mirror of fleet catalog):

```text
registry_id, fleet_catalog_epoch, ship_overlay_revision,
entries[]: {
  logical_id,           // e.g. prod.reactor.super_state
  product_kind,         // OBS | PROD | TRACK
  modality_family,
  schema_revision,      // semver-like MAJOR.MINOR.PATCH
  compatibility_group,  // optional fuse recipe grouping
  wire_profile_id,      // serialization profile
  sim_profile_id,       // often identical; may allow richer sim-only fields
  deprecation_state     // ACTIVE | DEPRECATED | RETIRED
}
```

**Ownership:** fleet publishes **catalog epoch**; ship may add **`ship_overlay`** entries for mission kits never uplinked.

---

## Namespace conventions

| Prefix | Kind | Example | Notes |
| --- | --- | --- | --- |
| `obs.` | observation | `obs.thermal.wall_12_k` | single-channel normalized |
| `prod.` | derivative product | `prod.reactor.super_state` | fusion output |
| `track.` | entity hypothesis | `track.contact.external` | lifecycle managed |
| `meta.` | registry / stamping | `meta.stamp.frame_v2` | not sensor physics |

Logical ids are **stable across hull classes**; missing instruments omit publish, they do not fork ids.

Field names inside payloads use **snake_case**; units live in **`unit_id`** enums, not suffix hacks.

---

## Schema revision semantics

**MAJOR** — breaking change (removed field, changed unit, altered confidence semantics). Consumers must bump subscription or run compat shim.

**MINOR** — backward compatible add (optional fields, new enum values with defaults). Old producers remain valid.

**PATCH** — documentation/clarification only; wire bytes unchanged.

### Compatibility rules

| Consumer age | Producer age | Rule |
| --- | --- | --- |
| same MAJOR | same MAJOR | full fidelity |
| consumer MAJOR + 1 | producer MAJOR | shim may downgrade optional fields; **required** gate fields must match |
| consumer MAJOR | producer MAJOR + 1 | producer MUST emit deprecated fields until fleet retires old consumers |
| RETIRED schema | any | ingest rejects with **`SCHEMA_RETIRED`**; replay uses archived decoder |

Fleet **track handshake** and **evidence bundles** carry **`schema_revision`** per slice; verifiers reject unknown MAJOR without policy flag.

---

## Wire vs sim serialization

| Profile | Use | Constraints |
| --- | --- | --- |
| **wire-v1** | ODN, fleet comms, evidence bundles | fixed field order for hashing; no sim-only debug blobs; max payload caps per class |
| **sim-v1** | in-process, holodeck-adjacent replay tools | may include ground-truth debug refs **stripped** before wire export |
| **archive-v1** | **T-cold** storage | wire-v1 bytes + registry epoch + decoder stub id |

**Normalization for hashing** (evidence bundles):

- canonical byte order per **wire-v1**
- timestamps as ship-clock nanoseconds integer
- floats rounded per **`numeric_policy_id`** in registry entry

Modding: third-party instruments register **`obs.*`** under **`ship_overlay`**; they MUST NOT collide with fleet **`prod.*`** ids without explicit **`compat_shim_id`**.

---

## Evolution workflow

1. Propose **MINOR** or **MAJOR** bump in fleet catalog draft.
2. Update fusion recipes and verifier tables if **gate** fields move.
3. Ship receives catalog epoch via maintenance package or subspace sync.
4. **DEPRECATED** entries live ≥ one mission cycle before **RETIRED**.
5. Replay decoders for **RETIRED** schemas remain in **archive** toolchain only.

Open modding API surface: read-only catalog export + **`ship_overlay`** write path under maintenance posture (**R2+** bootstrap).

---

## Codegen and testing hooks

Implementers should generate:

- subscription structs from **wire-v1**
- freshness checker tables from latency SLO doc
- golden vectors per **`schema_revision`** stored beside registry entry

Contract tests: round-trip **wire-v1** → hash → evidence bundle slice match.

---

## Computer integration (contracts)

**Publish**

- `schema.registry.epoch` — active catalog + overlay revision
- `schema.compat.health` — producers on deprecated revisions, pending shims

**Accept**

- overlay registration (**maintenance** class)
- fleet catalog apply (**C2** when security-sensitive ids change)

---

## Related docs

- Pipeline stamping — `sensor-data-architecture-pipeline-and-truth-layers.md`
- Retention and bundles — `sensor-retention-replay-evidence-and-fleet-tracks.md`
- Data tables stream template — `../../../reference/data-tables.md`
- Terminology — `../../../reference/terminology.md`
