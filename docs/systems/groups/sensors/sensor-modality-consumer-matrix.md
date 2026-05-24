# Sensor modality × consumer matrix (v0)

## Purpose

Sanity-check **who should subscribe** to which **modality family** outputs before wiring sims or allocators. This is intentionally **consumer-oriented** — per-hull instrumentation defaults live in `sensor-instrument-suites-by-class-and-role.md` (**Q-043**).

Families and product kinds (`OBS` / `PROD` / `TRACK`) match `sensor-data-architecture-pipeline-and-truth-layers.md`.

## Legend

| Code | Meaning |
| --- | --- |
| **pri** | Primary sink: verifier, closed loop, or operator picture is wrong without it |
| **sec** | Secondary: fusion input, corroboration, or situational richness |
| **gate** | Drives **interlocks / policy gates** (sometimes binary allow/deny bits) |
| **opt** | Discretionary — mission posture, exploration tier, player preference |

**—** means “not a normal subscriber” (exception paths may still exist for diagnostics).

---

## Matrix: modality family × consumer domain

Consumer domains stay **subsystem-shaped**, not hull-shaped.

| Modality family | Reactor / EPS / warp supervision | Flight ops & docking verifier | Tactical & fire-control cueing | Shields / deflector supervisory | Transport interlocks | Life-support / medical (`../life-support/life-support-architecture-procedures-and-supervision.md`) | Command security / auth | Comms sensor-share (**fleet**) | Science / exploratory |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| **Powerplant / engineering** | pri | sec (plume/proximity thermal where modeled) | sec (EM coupling to emitters indirectly) | sec | gate (thermal/EM stress on pods when relevant) | sec (facility power/load correlation) | — | sec (aggregate “engineering stress” synopsis) | opt |
| **Propulsion fields** | pri | pri (alignment, impulse demand truth) | sec | gate (warp field / harmonic coordination with shields) | sec | — | — | sec (formation nav inputs) | opt |
| **Hull / structural / containment** | sec | pri (obstructions, docking loads) | sec (damage control picture) | pri (grid mechanical stress correlation) | gate (SITE integrity arcs) | sec (zone breach correlation) | sec (evac corridors, pressure cascades at building scale) | sec (hull emission / IFF correlation) | opt |
| **Habitability / environmental** | sec | sec (carrier bay atmosphere if separated) | — | sec (environmental harmonic noise for sensitive modes) | gate (biosite / quarantine motifs) | pri | gate (presence vs sterile field) | — | sec (planetary precursor context) |
| **External navigation / traffic** | — | pri | pri (cue quality for tracks; not a substitute for `TRACK`) | sec (nav deflector coupling) | — | — | sec (traffic clears for restricted ops) | pri (shared picture / correlation) | opt |
| **Tactical / threat** | sec | gate (traffic / hazard declarations) | pri | gate (`FIRE_SYNC`, threat arcs) | gate (shields/weapons EMC vector) | — | gate (battle posture escalation inputs) | pri | opt |
| **Internal logistics / presence** | — | gate (traffic inside shuttlebay lines) | — | — | gate (routing / site clearance summaries) | sec | pri | sec (sensor packages rarely include internals by default policy) | — |
| **Science / survey** | opt | gate (high-power beams vs traffic policies) | sec (passive EW / classification seeds) | sec (sensor-through-grid modes) | opt | sec (bio scan assist) | — | sec (shared datasets) | pri |

---

## Orthogonal signals (attach to OBS/PROD, not always a “family”)

| Signal | Typical consumers |
| --- | --- |
| **`WEAPONS_EMC_REGIME`** | Transport (**gate**), tactical displays (**sec**), sensitive suites marked **EMC_DEGRADED** |
| **Directed-energy discharge correlate** | Tactical (**pri** for flash truth), EW classification (**sec**), transport (**gate**) |
| **Allocator / shedding posture hooks** | Reactor supervising products often fuse engineering + tactical load; consumes **engineering** modalities **pri**, **environmental** **sec**, **sci** sometimes **gate** |

---

## Using this during implementation

When adding a new consumer (for example auxiliary craft flight computer):

1. Mark which families are **pri** vs **gate** vs **sec** — anything **gate** belongs in verifier tables with explicit freshness bounds.
2. If a modality is absent on a hull, degrade listed **sec** tiers first; challenge **gate** failures require posture or redundant instruments per `sensor-instrument-suites-by-class-and-role.md`.

---

## Related

- Pipeline & truth layers — `sensor-data-architecture-pipeline-and-truth-layers.md`
- Class / mission kit instrumentation — `sensor-instrument-suites-by-class-and-role.md`
- Personnel locating — `personnel-locating-and-privacy.md`
- Life-support consumer semantics — `../life-support/life-support-architecture-procedures-and-supervision.md`
