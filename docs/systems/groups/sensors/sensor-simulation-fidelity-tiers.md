# Sensor simulation fidelity tiers (v0)

## Purpose

Answer **Q-049**: intentional **simulation fidelity tiers**—full physics vs scripted tiles vs abstract track generators—across solo game, **Oberth** sandbox, stress-test harness, and target full-stack sim.

Maps **modality families** to **implementation classes** so engineering effort and test surfaces stay scoped.

---

## Runtime profiles

| Profile | Primary use | Sensor goal | Typical hull |
| --- | --- | --- | --- |
| **P0 — solo narrative** | story + away missions | believable UI; minimal backend | player ship abstracted |
| **P1 — Oberth sandbox** | manual flight, local ops | L0–L2 flight + local contacts | **S** auxiliary |
| **P2 — ship stress harness** | M3, shedding, verifier load | Class A **PROD** paths real; bulk faked | **L** partial |
| **P3 — integrated sim** | multi-crew / VR target | family-accurate pipelines end-to-end | **L** reference |

Profiles compose: P1 may run inside P3 as a nested craft controller.

---

## Implementation classes

| Class | Description | When to use |
| --- | --- | --- |
| **F0 — stub** | constant or scripted scalar | P0 placeholders; missing **opt** modalities |
| **F1 — scripted tile** | deterministic timeline or zone table | corridor presence, simple env summaries |
| **F2 — reduced physics** | lightweight dynamics (tracks, thermal RC, pressure network) | P1 nav, P2 reactor margins |
| **F3 — instrument chain** | OBS → normalize → fuse → PROD per pipeline doc | **req** modalities on P2/P3 |
| **F4 — correlated fleet** | F3 + fleet track handshake + evidence bundles | squadron / multiplayer P3 |

**Rule:** **gate** modalities never use **F0** on profiles above P0 unless explicit **`SUITE_GAP`** degraded scenario.

---

## Modality family × profile matrix

Legend: cell = minimum implementation class for that profile.

| Modality family | P0 solo | P1 Oberth | P2 stress | P3 integrated |
| --- | --- | --- | --- | --- |
| Powerplant / engineering | F0–F1 | F1 (shuttle EPS only) | F3 | F3 |
| Propulsion fields | F0 | F2 | F3 | F3 |
| Hull / structural | F1 | F2 | F3 | F3 |
| Habitability / environmental | F1 | F1 (cockpit only) | F2 | F3 |
| External navigation / traffic | F1 | F2 | F3 | F3 |
| Tactical / threat | F1 scripted tracks | F2 abstract track generator | F3 | F3 + F4 optional |
| Internal logistics / presence | F1 | F0–F1 | F2 | F3 |
| Science / survey | F0 | F1 | F2 | F3 |

---

## Abstract track generator (P1 tactical minimum)

For Oberth sandbox without full EMS physics:

- spawn **`track.contact`** with kinematic state + noise
- publish **`source_mixture`** fixed to **`SYNTHETIC_SEED`**
- flight verifier uses closure geometry **F2**; fire control remains disconnected or **F0**

Upgrade path to P3: replace generator with **F3** tactical chain; retain same **`track.*` logical ids** per schema registry.

---

## Scripted tiles (P0 / P1 habitability)

Zone and corridor products may read from authored tables:

```text
zone_id, occupancy_class, temp_k, pressure_kpa, timestamp
```

Pipeline still wraps rows as **`prod.*`** with **`confidence=1.0`** and **`producer_service_id=SCRIPT_TILE`**. UI badges **`SYNTHETIC`** in diagnostics posture.

---

## Test surface mapping

| Test type | Profile | Families exercised |
| --- | --- | --- |
| Verifier latency budget | P2 | powerplant, EMC, transport gates |
| M3 shedding transitions | P2 | all **req** on **L** row |
| Manual bay capture | P1 | external nav + hull |
| Privacy / loc modes | P3 (or P2 with presence **F2**) | internal logistics |
| Evidence bundle replay | P3 | retention + schema **wire-v1** hashes |
| Fleet correlate | P3 + F4 | external nav + tactical |

---

## MVP recommendation

Ship computer MVP targets **P2** on **L** explorer reference with:

- **F3** for Class A **PROD** rows in latency SLO table
- **F1** for science bulk and non-gate presence
- **F4** deferred until multiplayer milestone

Oberth **P1** ships as **F2** nav + **F1** env without blocking core allocator work.

---

## Computer integration (contracts)

**Publish**

- `sim.sensor.profile` — P0–P3 active profile + per-family impl class map
- `sim.sensor.synthetic_flags` — which streams are F0/F1 for operator badges

**Accept**

- profile select at sim boot (dev / mission manifest)

---

## Related docs

- Instrument suites — `sensor-instrument-suites-by-class-and-role.md`
- Pipeline — `sensor-data-architecture-pipeline-and-truth-layers.md`
- Flight manual craft — `../flight-operations/flight-guidance-paths-and-safe-volumes.md`
- Schema registry — `sensor-schema-registry.md`
