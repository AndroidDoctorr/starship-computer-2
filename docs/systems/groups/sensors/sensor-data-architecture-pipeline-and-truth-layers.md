# Sensor data architecture: pipeline and truth layers (v0)

## Purpose

Give a **single baseline** for how the ship earns **situation awareness**: from reactor thermocouples to long-range scans, sickbay airflow, corridor presence hints, and “someone just discharged a beam.” This page is **infrastructure-first**—wiring, contracts, and layering—not a complete catalog of every instrument on every class.

It tightens overlap with existing docs that already assume telemetry (fusion/warp supervision, shields/weapons EMC, authorization presence, flight constraint confidence) without duplicating their physics.

**Scope (this doc)**

- how raw **observations** become **products** subscribers can trust
- **stamping**, **freshness**, and **confidence** semantics shared across subsystems
- **distribution**, **QoS posture**, and **who may subscribe** under policy
- a **modality family** outline so simulation and schemas have stable buckets

**Companion pages (sensor group)**

- per-class instrumentation and mission kits — `sensor-instrument-suites-by-class-and-role.md` (**Q-043**)
- retention, replay, evidence bundles, fleet tracks, latency SLOs — `sensor-retention-replay-evidence-and-fleet-tracks.md` (**Q-044**)
- personnel locating and privacy — `personnel-locating-and-privacy.md` (**Q-047**)
- schema registry — `sensor-schema-registry.md` (**Q-048**)
- simulation fidelity tiers — `sensor-simulation-fidelity-tiers.md` (**Q-049**)

---

## Sensors as cross-cutting infrastructure

Treat sensing as a **data plane**, not “gear you attach to missions.” Almost every verifier and allocator already depends on fused state:

| Consumer (examples) | Needs from sensor plane |
| --- | --- |
| Reactor / EPS / warp supervision | redundancy-aware thermal, plasma, coil, injector agreement |
| Flight ops | closure rates, corridor clearance confidence, obstruction truth |
| Tactical | tracks, EW state, EMC regime inputs for gates |
| Environmental / life-support | zone pressure, O₂/CO₂, temperature, microbial flags (`../../life-support/life-support-architecture-procedures-and-supervision.md`) |
| Authorization / security | conservative **presence-class** corroboration, not entertainment video by default (`../command-security/command-security-architecture.md`) |
| LCARS layout | prioritized panes keyed off posture + freshness |

Prefer **explicit contracts** (“this product arrives within X ms nominal, degraded when…”) over ad hoc per-console queries.

---

## Modality families (catalog outline)

Assignments to role or hull class live in `sensor-instrument-suites-by-class-and-role.md` (**Q-043**); here we only carve **stable families** every schema can tag (`modality_family`).

| Family | Typical sources | Representative quantities | Notes |
| --- | --- | --- | --- |
| **Powerplant / engineering** | core chamber, breeder, coolant loops, injector trains | temps, neutron proxy, flow, pressure drops, seismic/vibration | aligns with supervisory fusion in `../../power-and-propulsion-basics.md` |
| **Propulsion fields** | nacelles, coils, intermix manifold, impulse feeds | stability indices, phase error, thrust demand vs achieved | overlaps EPS telemetry |
| **Hull / structural / containment** | stress patches, micrometeoroids, EPS arc sniffers | breach risk, deformation rates | feeds M3 hull row |
| **Habitability / environmental** | zone sensors, Sickbay manifold | temps, RH, contagion filters, sterile field pressure | integrated with zoning + overlays in life-support docs (`../../life-support/life-support-architecture-procedures-and-supervision.md`) |
| **External navigation / traffic** | deflector-aligned suites, proximity, IFF | contacts, bearings, rangefinders, corridor traffic hints | feeds flight verifier |
| **Tactical / threat** | active/passive EMS, gravitic seeds | tracks, EW classification, launcher readiness correlation | cues fire control interfaces only |
| **Internal logistics / presence** | door pressure differentials, combadge readers, biometric pads | occupancy class, chokepoint flow | fused conservatively for security |
| **Science / survey** | wideband passive, planetary probes | signatures, anomaly tags | intentionally broad—mission-specific |

Weapons **discharge** is both an **engineering EMC event** (`WEAPONS_EMC_REGIME`) and possibly a **spectral spike** detected externally; keep those as **orthogonal observations** fused into tactical products.

---

## Observations vs products vs tracks

Avoid flattening everything into one blob.

### Observation (`OBS`)

Digitized output of a physical or synthetic instrument plus **minimal** conditioning (units, calibration id, saturation flags).

Examples: single thermocouple millivolts interpreted to Kelvin beam element `T_wall_12`.

### Derivative product (`PROD`)

A **computational fusion** consuming one or many `OBS`: subsystem estimates (“stable plasma pocket”), zone summaries (“Sickbay suite 4 mean temp”), or image-like tiles with metadata.

Examples: **`REACTOR_SUPER_STATE`**, **`ZONE_ENV_SUMMARY_A`**, **`EMC_BATTLE_NOISE_INDEX`**.

### Track / object hypotheses (`TRACK`)

Time-extended hypotheses about entities outside or inside hull (friendly, unknown, phantom). Tracks carry **confidence**, **lifecycle** (coast vs firm), **source mixture** (“70% gravimetric seed, 30% EMS”).

Tactical UI subscribes to **tracks**, not raw feeds, except in **diagnostics posture** (`../../../computer/operations/diagnostics.md`).

Naming hint: **`obs.` / `prod.` / `track.` prefixes** during schema churn.

---

## Stamping and coherence

Every published frame MUST carry sufficient metadata for **replay**, **dual-core ingest**, and **staleness**:

- **`instrument_id`** or **`producer_service_id`** (who emitted)
- **`modality_family`**, **`channel_logical_id`** (what concept)
- **`ship_time_stamp`** aligned to authoritative ship clock domain
- **`sequence_no`** monotonic **per logical stream** (matches redundancy expectations in `../../../computer/redundancy-and-failover.md`)
- **`frame_id`** correlation when one physical event splits across channels
- **`reference_frame_id`** where spatial meaning exists ( hull body, docking port P, stellar inertial—not all products need spatial frames

**Stale policy:** downstream verifiers classify inputs as `FRESH`, `AGED`, `CONJECTURAL`, `HELD` depending on timestamps vs loop deadlines (reactor loops vs LCARS repaint).

---

## Quality: redundancy, disagreement, confidence

Reuse the spirit (not necessarily numeric parity) of **sensor-confidence bands** documented for warp/reactor envelopes in `../../power-and-propulsion-basics.md`:

- compare **redundant** sensors on the same state variable
- detect **drift**, **dropout bursts**, **impossible cross-channel pairs**
- publish **`confidence ∈ [0,1]`** with **`disagree_code`** enumerations

**Rule:** safety-related products default to **conservative fusion** (min trust, rate-limited ramp) when confidence drops—never “average away” a breach warning.

---

## Pipeline stages (logical, not org chart)

1. **Acquire** — front-end digitization, anti-alias where applicable, hardware fault flags
2. **Normalize** — units, calibration apply, saturation clamp, EMC noise tagging
3. **Correlate** — align time windows, pair related frames (`frame_id`)
4. **Fuse / estimate** — redundant merge, Kalman-style or simpler weighted estimators per product class
5. **Policy gate** — posture, zone classification, authorization filter **before** wide fan-out
6. **Publish** — topic streams with QoS (see below)
7. **Persist (selective)** — high-rate engineering often **ring-buffer**; critical incidents and command-relevant bundles **durable** (see `sensor-retention-replay-evidence-and-fleet-tracks.md`)

Vector/signal compute lives in the architecture fabric (`../../../computer/architecture.md`).

---

## Truth layers (informal)

For discussion and UI labeling—not a formal security label:

| Layer | Meaning | Example |
| --- | --- | --- |
| **T0** | raw normalized observation | thermocouple packet |
| **T1** | subsystem-local estimate | pocket temperature field reduced to scalar margin |
| **T2** | cross-subsystem fused | “impulse thermal + EPS load + coolant return” health index |
| **T3** | mission / operator world model | tactical picture, deck occupancy heatmap for command |

Higher layers **depend** on lower; invalidation propagates upward (e.g., EMC storm drops EMS classification confidence and therefore track quality).

---

## Distribution, QoS, and network reality

- **Class A / safety fabric** carries **supervisory** products and command-adjacent telemetry with strict latency (`../../../computer/network-topology.md`).
- **Bulk science** or holodeck-adjacent dumps must not **starve** Class A; shape with **rate caps** and **edge pre-aggregation**.
- **Subscriptions** are explicit: consoles declare **interest sets**; core enforces **role + posture + zone**.

**EMC coupling:** when weapons EMC regime is `DISCHARGE` or worse, mark affected modalities `EMC_DEGRADED` and optionally **gate** high-fidelity science products—mirrors transport interlock philosophy.

---

## Posture and M3 interaction

`../../../computer/operations/m3-survival-matrix.md` already implies **sensor shedding**: narrow vs broad operations. Implement as **product tier** flags:

- **SURVIVE** — always-on minimal external + hull + powerplant criticals
- **OPERATE** — standard navigation and threat awareness
- **EXPLORE** — science payloads, discretionary survey

Shedding **reduces publisher rates** and **increases conjectural reliance** rather than silently zeroing telemetry (operators see “held / synthetic coast” badges).

---

## Authorization and visibility

Two independent axes:

1. **Cyber role** — rank, departmental role, credential at console
2. **Physical corroboration** — presence sensors (conservative summaries)

Interior “where is everyone?” for **dramatic realism** conflicts with privacy; default per `../command-security/command-security-architecture.md`: **presence class** (`UNOCCUPIED`, `LOW_CONFIDENCE_PRESENCE`, `IDENTIFIED_CREW_COUNT`, etc.), not latent tracking of individuals without cause and policy.

Science or medical suites may temporarily elevate Sickbay fidelity under **ethical logging** posture—see `personnel-locating-and-privacy.md` (**Q-047**).

---

## Integration touchpoints

- **Flight guidance** verifier consumes navigation + hull products for constraint confidence (`../flight-operations/flight-guidance-paths-and-safe-volumes.md`)
- **Tactical EMC** regimes gate transport (`../mission-payload/tactical-weapons/offensive-weapons-and-fire-control.md`)
- **Matter-antimatter** disagreement handling already models sensor fault taxonomy (`../power-generation/matter-antimatter-fuel-injection.md`)
- **Cross-subscriber sanity checks** — `sensor-modality-consumer-matrix.md`

---

## Next documentation steps

1. Life-support zoning and arbiter tie-ins once **`ZONE_ENV`** products are exercised in sim (`../../life-support/life-support-architecture-procedures-and-supervision.md`)
2. Worked examples: “from coil phase error OBS to commanded warp verifier input” sequence diagram (optional companion page)
3. Per-field schema payloads in data files per `sensor-schema-registry.md` (**Q-048**)

