# Sensor instrument suites by hull class and role (v0)

## Purpose

Answer **Q-043**: which **modality families** are **required**, **optional**, or **mission-kit** on each abstract hull scale and common role profile—without changing the **consumer domains** in `sensor-modality-consumer-matrix.md`.

Use this page for sim scaffolding defaults, retrofit stories, and avoiding empty stubs on hulls that never mount a given instrument chain.

Families and product kinds match `sensor-data-architecture-pipeline-and-truth-layers.md`.

---

## Hull scale abstraction

Docs elsewhere use **small / medium / large** abstract classes. Named references are **examples**, not exhaustive canon counts:

| Scale | Named reference (example) | Redundancy posture | Typical mission payload |
| --- | --- | --- | --- |
| **S — small** | Oberth-class surveyor, runabout, shuttle | minimal; many modalities **single-string** | science or courier, rarely full tactical |
| **M — medium** | Miranda / Nebula-scale | selective duplication on **gate** modalities | balanced ops + one specialty |
| **L — large** | Galaxy-class explorer | broad redundancy on safety and nav/tactical **pri** paths | full explorer stack + discretionary science |

**Rule:** when a modality is **required** but only one physical string exists, downstream verifiers treat confidence as **capped**—never pretend dual-core agreement.

---

## Role profiles (orthogonal to scale)

Role sets **default mission-kit emphasis**; it does not remove **required** rows for the hull scale.

| Role profile | Emphasis | Typical kit swaps |
| --- | --- | --- |
| **Explorer (default L)** | external nav + science breadth | long-range passive upgrade, planetary probe bays |
| **Tactical / patrol** | threat EMS + fire-control cue quality | active array upgrade; science **opt** shed first |
| **Courier / transport** | traffic + hull integrity | minimal science; enhanced internal logistics |
| **Science-heavy** | survey + bio precursor | high-power active beams; deflector-coupled modes |
| **Auxiliary craft** | local nav + minimal habitability | inherits mothership policy caps when embarked |

---

## Modality × hull scale matrix

Legend: **req** = must exist for class certification; **opt** = factory or refit option; **kit** = mission loadout only; **—** = not normally mounted (diagnostics may still consume **sec** inputs from other hulls in formation).

| Modality family | S — small | M — medium | L — large |
| --- | --- | --- | --- |
| **Powerplant / engineering** | req (single string) | req (partial redundancy) | req (redundant **pri** paths) |
| **Propulsion fields** | req | req | req |
| **Hull / structural / containment** | req (coarse grid) | req | req (dense patch grid) |
| **Habitability / environmental** | req (zone summaries) | req | req (+ Sickbay manifold **req**) |
| **External navigation / traffic** | req (short-range bias) | req | req (+ long-range **opt** → often **req** on explorer) |
| **Tactical / threat** | opt or kit | req (limited arcs) | req |
| **Internal logistics / presence** | opt (combadge-only minimum) | req (chokepoint subset) | req (full corridor graph) |
| **Science / survey** | kit | opt | req (baseline passive); **kit** for high-power active |

---

## Mission kit catalog (v0)

Kits are **manifest objects** with install/uninstall procedures and allocator hooks—not silent runtime flags.

| Kit ID | Adds / upgrades | Typical scale | Notes |
| --- | --- | --- | --- |
| **KIT-SCI-LR-PASSIVE** | wideband passive, anomaly tagging PROD | M, L | raises science posture tier; EMC-sensitive |
| **KIT-SCI-ACTIVE-ARRAY** | high-power active survey | L (rarely M) | **gate** vs flight traffic policies |
| **KIT-TAC-ARRAY-PLUS** | threat EMS redundancy, finer track seeds | M, L | couples to `FIRE_SYNC` readiness cues only |
| **KIT-DIPLO-MINIMAL** | strips **kit** science; keeps nav + comms share | any | guest / treaty posture; internal presence stays **req** on L |
| **KIT-INTERNAL-PRESENCE-DENSE** | corridor imaging adjuncts → presence fusion only | L | privacy policy unchanged—see `personnel-locating-and-privacy.md` |

Uninstalling a kit must **degrade** listed **sec** and **opt** consumers first; **gate** failures require posture downgrade or redundant instrument per row above.

---

## Era refits (additive, not replacement)

Refits **add capability** or **replace strings**; they do not rename modality families.

| Refit class | Typical sensor effect | Documentation hook |
| --- | --- | --- |
| **R1 — string refresh** | same family, better calibration id, lower noise floor | update `instrument_id` map only |
| **R2 — aperture / array** | upgrades **external nav** or **tactical** from **opt** → **req** on M | manifest `KIT-*` absorbed into baseline |
| **R3 — compute / fusion** | faster **PROD** publish rates; unchanged physics front-ends | latency SLO table in `sensor-retention-replay-evidence-and-fleet-tracks.md` |
| **R4 — privacy retrofit** | corridor adjuncts re-tuned to **presence-class** outputs only | ties to **Q-047** products |

---

## Galaxy-class explorer (L + Explorer) worked example

Default **reference implementation** for sims targeting Enterprise-D-shaped play:

| Family | Mount posture | Notes |
| --- | --- | --- |
| Powerplant / engineering | req, triple redundancy on core observables | feeds `REACTOR_SUPER_STATE` |
| Propulsion fields | req, dual nacelle symmetry checks | warp + impulse |
| Hull / structural | req, dense | M3 hull row |
| Habitability | req, per-`PZ` + Sickbay | `ZONE_ENV_SUMMARY_*` |
| External navigation | req, long-range + traffic | flight verifier **pri** |
| Tactical / threat | req | track pipeline **pri** |
| Internal logistics / presence | req, combadge + chokepoints | auth corroboration **pri** |
| Science / survey | req passive; **kit** active when mission demands | astrometrics-heavy |

Auxiliary **Oberth** in the same sim: **S** row + **Science-heavy** kit; no full tactical array; mothership **fleet** correlation supplies external **TRACK** context when linked.

---

## Computer integration (contracts)

**Publish**

- `sensor.suite.profile` — scale, role, active kit ids, refit revision
- `sensor.modality.health` — per-family string count, redundancy class, last calibration epoch

**Accept**

- mission manifest kit attach/detach (**C2** with engineering + ops ack on **gate** modalities)
- refit staging commands under maintenance posture

**Verifier**

- consumers declare required families; missing **req** rows fail closed to degraded posture with explicit **`SUITE_GAP`** codes

---

## Related docs

- Modality × consumer matrix — `sensor-modality-consumer-matrix.md`
- Pipeline baseline — `sensor-data-architecture-pipeline-and-truth-layers.md`
- Flight / tactical consumers — `../flight-operations/flight-guidance-paths-and-safe-volumes.md`, `../mission-payload/tactical-weapons/offensive-weapons-and-fire-control.md`
- Comms sensor share — `../comms-data/ship-to-ship-and-fleet-comms.md`
