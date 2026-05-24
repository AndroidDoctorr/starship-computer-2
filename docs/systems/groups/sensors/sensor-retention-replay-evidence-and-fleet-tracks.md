# Sensor retention, replay, evidence bundles, and fleet track correlation (v0)

## Purpose

Answer **Q-044**: extend the baseline pipeline with **durable retention**, **forensic replay** guarantees, **cryptographic evidence bundles** tying sensor products to commanded actions, **fleet cross-ship track handshake**, and **latency SLO tables** per product class.

Anchored on ingest/stamp/confidence contracts in `sensor-data-architecture-pipeline-and-truth-layers.md` and command evidence in `../../../computer/commands/verification-evidence.md`.

---

## Retention tiers (storage posture)

High-rate engineering telemetry is mostly **ephemeral**; legal and safety-adjacent products are **durable**. Three tiers:

| Tier | Name | Typical contents | Default retention (nominal ops) | Access |
| --- | --- | --- | --- | --- |
| **T-hot** | ring buffer | raw **OBS** high-rate, short **PROD** rolls | seconds–minutes (size-capped) | diagnostics posture; engineering consoles |
| **T-warm** | incident ring | posture transitions, interlock vectors, track lifecycles, C2+ command envelopes | hours–days (M-dependent) | ops replay; security investigation |
| **T-cold** | archive | signed bundles, message-of-record adjacency, selected track exports | mission + fleet policy (months–years for legal class) | scoped retrieval; WORM-biased where noted in command-security docs |

**Shedding rule:** M3 narrows **T-hot** depth and **T-warm** capture triggers first; **T-cold** append for security/legal classes continues unless explicit storage fault.

---

## Selective persist triggers

Automatic promotion from **T-hot** → **T-warm** / **T-cold**:

| Trigger class | Examples | Minimum captured artifacts |
| --- | --- | --- |
| **Posture** | yellow/red alert, M2/M3 entry | product snapshots + shedding flags |
| **Safety interlock** | transport deny, warp inhibit, reactor trip | interlock vector + contributing **PROD** stamps |
| **Command C2+** | weapons arm, lockdown, warp engage | full verification evidence bundle + sensor context slice |
| **Track event** | hostile classification change, IFF flip | **TRACK** state + source mixture |
| **Disagreement** | redundant sensor split beyond threshold | disagreeing **OBS** windows + fusion decision log |
| **Operator mark** | “record for investigation” | time window bracketing mark |

---

## Forensic replay guarantees

Replay means **reconstructing what the computer knew** at time *t*, not necessarily re-running full physics.

| Guarantee level | Meaning | Required metadata |
| --- | --- | --- |
| **R0 — stamp replay** | reproduce published **PROD**/**TRACK** timeline with original confidence badges | `sequence_no`, `ship_time_stamp`, `producer_service_id`, policy revision |
| **R1 — observation re-fusion** | recompute selected **PROD** from retained **OBS** windows | calibration ids, `frame_id` correlation, fusion recipe id + revision |
| **R2 — command coupling** | prove which sensor snapshots were bound into a command’s evidence bundle | `evidence.bundle_id` ↔ sensor slice hash table |

**Non-guarantee:** if **T-hot** rolled off before trigger, replay shows **`HELD` / `CONJECTURAL`** gaps explicitly—never silent backfill.

Diagnostics posture may subscribe to **R1** paths for engineering; tactical replay defaults to **R0** unless court order / fleet policy elevates.

---

## Cryptographic evidence bundles (sensor ↔ command)

Extends `verification-evidence.md` with **sensor context items** for **C2+** commands whose safety envelope depends on live telemetry.

### Bundle shape (sensor adjunct)

Each bundle may include `evidence.sensor_context`:

```text
bundle_id, policy_revision_id, command_envelope_hash,
sensor_slices[]: {
  logical_stream_id, product_kind, first_sequence, last_sequence,
  merkle_root_or_hash, ship_time_span,
  confidence_summary, stale_flags[]
},
attestation: { signing_key_epoch, producer_service_id, signature }
```

**Rules**

- Slices reference **logical streams** (see `../../../reference/data-tables.md`), not raw memory pointers.
- Hash covers **normalized** payload bytes (post-units, pre-UI formatting).
- Missing or stale required streams → command deny per verification class; degraded substitutes must cite **`M2/M3` waiver codes**.

Security incidents, weapons state changes, and lockdown events use **WORM-biased** append to **T-cold** with bundle signatures.

---

## Fleet cross-ship track handshake

Formation and squadron ops need **correlated tracks** without merging incompatible trust. Application-layer packages ride comms **Operations data** family (`../comms-data/ship-to-ship-and-fleet-comms.md`).

### Handshake phases

1. **Advertise** — ship publishes `FLEET_TRACK_CAP` (supported schema revision, max track count, staleness bound).
2. **Subscribe** — receiver declares interest set (friendly only, unknown included, volume filter).
3. **Delta sync** — `FLEET_TRACK_DELTA` messages carry track id, pose covariance summary, classification, **source mixture**, and **origin ship identity**.
4. **Correlate** — local fusion service assigns **correlation id** or spawns parallel hypothesis; never auto-upgrade unknown to friendly without IFF policy.

### Trust rules

| Field | Treatment on ingest |
| --- | --- |
| Friendly IFF + valid signature | may fuse into local **TRACK** as **sec** source |
| Unknown / uncorrelated | spawns **phantom** or **foreign** track lane; tactical UI badges origin |
| Stale beyond SLO | downgrade to **CONJECTURAL**; do not gate C3 alone on foreign track |

**Latency:** fleet deltas are **best-effort**; local **pri** sensors remain authoritative for **gate** decisions on own ship.

---

## Latency SLO tables (nominal M0/M1)

Values are **targets** for verifier freshness checks; degraded modes widen bounds per `../../../computer/operations/degraded-modes.md`.

### Class A — safety / supervisory **PROD**

| Logical product (examples) | Nominal max age (ms) | Aged threshold (ms) | Notes |
| --- | --- | --- | --- |
| `REACTOR_SUPER_STATE` | 100 | 250 | sub-100ms publish target |
| `ZONE_ENV_SUMMARY_*` (critical PZ) | 500 | 1500 | life-support **pri** |
| `EMC_BATTLE_NOISE_INDEX` / weapons EMC regime | 50 | 150 | transport **gate** |
| Transport interlock vector inputs | 100 | 300 | composite of several **PROD** |

### Class B — navigation / tactical **PROD** and **TRACK**

| Logical product | Nominal max age (ms) | Aged threshold (ms) | Notes |
| --- | --- | --- | --- |
| Own-ship **TRACK** update (tactical **pri**) | 200 | 800 | UI may interpolate; verifiers may not |
| External nav closure / corridor clearance | 300 | 1000 | flight verifier |
| Fleet **TRACK** delta (foreign) | 500 | 2000 | never **pri** alone for C3 |

### Class C — presence / logistics **PROD**

| Logical product | Nominal max age (ms) | Aged threshold (ms) | Notes |
| --- | --- | --- | --- |
| Zone presence-class summary | 1000 | 5000 | auth corroboration **sec** |
| Comb-badge routing hint | 2000 | 8000 | not sole factor for C2+ |

### Class D — science / bulk **OBS** / **PROD**

| Logical product | Nominal max age (ms) | Aged threshold (ms) | Notes |
| --- | --- | --- | --- |
| Survey tile / spectral cube | 5000 | 30000 | rate-capped; EMC may **gate** |
| Raw **OBS** (diagnostics only) | n/a | n/a | operator-triggered capture |

Verifiers map ages to `FRESH`, `AGED`, `CONJECTURAL`, `HELD` per pipeline doc.

---

## Computer integration (contracts)

**Publish**

- `sensor.retention.posture` — tier depths, storage faults, legal hold flags
- `sensor.replay.capability` — supported guarantee level per stream class
- `fleet.track.correlation` — active subscriptions, correlation health

**Accept**

- legal hold on streams (**C2** security / medical policy)
- fleet track subscribe/unsubscribe (**C1** ops with squadron membership)

**Audit**

- bundle signatures verified on **T-cold** read; tamper attempts logged

---

## Related docs

- Pipeline baseline — `sensor-data-architecture-pipeline-and-truth-layers.md`
- Verification evidence — `../../../computer/commands/verification-evidence.md`
- Command security audit minimums — `../command-security/command-security-architecture.md`
- Fleet comms — `../comms-data/ship-to-ship-and-fleet-comms.md`
- Data tables (stream template) — `../../../reference/data-tables.md`
