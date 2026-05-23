# Life-support architecture, supervision, and procedures (v0)

## Purpose

Define how the ship maintains a **survivable human environment** across **zones**, how failures **contain** rather than diffuse, how the **computer supervises** setpoints versus local controllers, and how **posture (M‑modes)** trims comfort without bargaining away **floors**.

This doc stays **architecture and procedure‑shaped**. Per‑class manifold blueprints and full water chemistry are deliberate simplifications wherever noted.

---

## Safety stance

- **Safety‑critical by default** — comparable to reactor supervision: local fast loops exist, but **cross‑zone coordination**, **floors**, and **auditability** live in policy the main computer enforces (`../../../computer/authority/authorization.md`, `../../../computer/commands/preemption.md`).
- **Security lockdown** must not silently disable containment hard‑limits or floors (`../command-security/command-security-architecture.md`).
- Life‑support acts are **eligible for automatic execution** during survival when delay increases risk (**M3** rules in `../../../computer/operations/m3-survival-matrix.md`).

---

## Functional domains

| Domain | Responsibility | Typical control surfaces |
| --- | --- | --- |
| **Atmosphere** | O₂ partial pressure, CO₂ scrub, trace contaminant breakout, ventilation rate | scrubber banks, variable fresh makeup, manifold routing |
| **Pressure** | Zone pressure bands relative to datum, slam‑door and soft‑isolate cues | blower / relief interlocks tied to hull state |
| **Thermal** | Dry‑bulb and radiant comfort vs survival bands per zone profile | fluid loops exchanging with **radiator/rejection budget** shared with cryo/high‑energy loads (`../power-generation/cryo-and-magnetic-plant-bus.md`) |
| **Humidity / condensate** | Upper/lower RH guards, condensation risk in cold passages | reclaim path into processing (detail optional sim depth) |
| **Water / waste** | Potable/regen mass balance abstraction; **grey/black** modeled as throughput + failure modes unless mission demands chemistry | outage → conservation procedures |
| **Biosafety / isolation** | Containment overlays for Sickbay quarantine vs shipwide baseline | overlays consume **presence / policy** tiers (**Q-047**) |
| **Medical environment** | Carve‑outs for OR, bio‑contain suites: tighter bands, prioritized power | **`MED_ENV_PRIORITY`** flag in arbiter hints |

Weapons and battle damage couple through **pressure loss**, **toxic intrusion**, **fire/smoke isolation**, not through life‑support owning tactical logic.

---

## Zoning model

**Pressure zone (`PZ`)** — smallest unit that may be **soft‑isolated** (valves damped, airflow reprofiled) without declaring full **hard airtight** segregation.

**Habitat island (`HI`)** — one or more PZs sharing **balancing capacity**: headers/distribution that allow **borrow** of scrubber or blower minutes when a neighbor spikes load.

**Section** — physical hull segmentation (often aligns with EPS **section rings** metaphor in power docs): electrical and life‑support **cross‑ties** tend to terminate at section boundaries where isolation is authoritative.

Naming is stable for telemetry: `PZ_ID`, parent `SECTION_ID`, optional `HI_ID`.

---

## Redundancy tiers

Rough ladder (simulation‑agnostic):

| Tier | Intent |
| --- | --- |
| **R0 — Floor** | Non‑negotiable minima per species policy: breathable band, dew/frost avoidance where critical, blackout‑safe egress lighting logic |
| **R1 — Redundant actuator path** | At least two routes to materially change scrub/thermal state for **each** critical PZ (N+1 blowers/scrub taps, rerouteable manifold) |
| **R2 — Island redundancy** | **Two** HI classes able to absorb a single island loss without violating floor in **paired** evacuation doctrine (class‑specific) |
| **R3 — Comfort stack** | Recirc aromas, discretionary humidity targeting, galley adjuncts |

**Verifier rule:** shedding may strip **R3 → R2 → R1** in that order **never** in reverse without explicit audited override.

---

## Cross‑zone balancing and asymmetry

- **Borrow contracts** — when zone A trends hot on CO₂ and neighbor B has scrub margin, supervisory layer issues **timed borrow** capped by contagion/smoke hypothesis state.
- **Asymmetric casualty** — battle damage disables one header; arbiter clamps **Allocator–life‑support** joint plan: propagate **localized relax** (crew alert, sweaters optional) rather than covertly stealing Sickbay oxygen.
- **Large hull assumption** referenced in **`mode-transitions`**: lowered life‑support **arbiter weight** assumes **telemetry proves** redundant HI capacity; if redundancy proof fails, clamp weight upward automatically (`../../../computer/operations/mode-transitions.md` life‑support note).

---

## Survivability floor vs operator intent

Separate:

- **`HAB_SURVIVABILITY_FLOOR`** — policy object; computer may enforce without comfort consent.
- **Comfort envelope** — human‑entered or cultural presets; discretionary under shedding.

Steps that widen floor (lower O₂ upper bound temporarily, raise CO₂ scrub latency) belong to **`C3`‑class** gated commands tied to documented incident ids where mission ethics allow (**authorization** linkage).

Smaller reversible comfort tweaks remain **narrow implicit carve‑outs** in **`control-transfer`** where policy allows (`../../../computer/authority/control-transfer.md`).

---

## Failure containment

Standard cascade language for sims:

1. **`LOCAL_TRIM`** — PID at local skid; anomalies flagged.
2. **`PZ_ISOL_SOFT`** — stop borrow, reshuffle inlet priorities, seal non‑critical penetrations programmatically.
3. **`PZ_ISOL_HARD`** — airtight state; egress only via override interlocks + audit.
4. **`HI_SUSPEND_BORROW`** — island withdraws goodwill capacity; survivors run on declared reserves timers.
5. **`SECTION_THERMAL_PROTECT`** — divert fluid paths to preserve floor in triage wedges (may sacrifice non‑critical PZs with explicit alerting).

Smoke/fire ties to **`command-security`** evacuation routes but **pressure strategy** stays life‑support unless security posture asserts battle lock.

---

## Computer integration

### Telemetry and products

Align with **`Habitability / environmental`** modality (`../sensors/sensor-data-architecture-pipeline-and-truth-layers.md`):

- publish **`ZONE_ENV_SUMMARY`** per PZ/HIs: pressures, temps, RH, scrub duty cycle, time‑to‑violation projections
- publish **`HI_BALANCE_MARGIN`** aggregates for redundancy proof hooks
- publish **`INCIDENT_STAGE`** enums matching containment ladder above for LCARS badges

Stale or disputed sensors drive **confidence down** → earlier soft‑isolate hints (avoid single thermistor optimism).

### Supervisory split

| Layer | Role |
| --- | --- |
| **Local skid** | millisecond‑scale actuator stability |
| **Section supervisor** | multi‑PZ coherence, smoke hypothesis routing |
| **Ship ecological coordinator** | cross‑section borrowing, Allocator coupling, Sickbay overlays, arbiter vectors |

Coordinator actions are ordinary **verified commands** on life‑support actuators—not a bypass of command lifecycle (`../../../computer/commands/lifecycle.md`).

### Allocator coupling

Life‑support subscribes to **electrical headroom**, **radiator margins**, **cryo/magnetic contention** summaries from propulsion/power docs (`../../power-and-propulsion-basics.md`, `../power-generation/cryo-and-magnetic-plant-bus.md`, `../propulsion/impulse-fusion-electric-and-plasma-routing.md`).

Thermodynamics competition is explicit: collapsing thermal margin raises **thermal protect** readiness before blindly stealing impulse budget.

---

## M3 survival interaction

Reuse matrix row verbatim intent (`../../../computer/operations/m3-survival-matrix.md`):

- **Always allowed**: atmosphere integrity to floor, structural pressure posture support, thermal safety band enforcement, critical medical environments
- **Conditional**: localized comfort relaxation when power budgeting demands it—must surface **crew visible notice** tier on LCARS
- **Denied**: arbitrary holodeck climate play, discretionary scenting, ornamental humidity fields

Emergency **replicator/medical fabrication** hooks remain **conditionally** gated by allocator + posture (holodeck doc pattern).

Transport under **M3** remains **life‑critical medical evac** carve‑outs only (`../mission-payload/transporters/safety-reliability-and-interlocks.md`).

---

## Mode transition health vector (life support)

Subsystem publishes **`health_vector_LS`** aligned with arbiter expectation (`../../../computer/operations/mode-transitions.md`):

| Band | Typical meaning |
| --- | --- |
| **M1** | drift in one/few zones past advisory; auto trim engaged |
| **M2** | multi‑zone divergence or borrow saturation trending |
| **M3** | floor protection / reserve timers armed; discretionary stack shed |
| **M4** | islands incapable of coordinated balance; sectional survival doctrine |

Trend and confidence fields must cite **sensor confidence** minima across participating PZs.

---

## Operational procedures (abstract IDs)

Treat as playbook hooks for missions; bind to auditing `procedure_ref` strings in command metadata when automating.

| ID | Name | Outline |
| --- | --- | --- |
| `LS-P-NORM` | **Normal ecology watch** | verify HI margins, reconcile borrow timers, Sickbay deltas logged |
| `LS-P-ISOZ` | **Single zone degradation** | `PZ_ISOL_SOFT` → escalate to HARD if containment timer expires |
| `LS-P-FIRE` | **Smoke / thermal runaway adjunct** | coordinate with security evacuation vector; inhibit borrow into toxic upstream |
| `LS-P-HULL` | **Hull breach coupling** | pressure sink rate estimate; preemptive isolate adjacent PZs; survival clock UI |
| `LS-P-POWER` | **Allocator harmonization** | explicit shed order negotiation with EPS; preserve medical flag |
| `LS-P-DECONTAM` | **Quarantine escalate** | overlay tighter bands; inhibit non‑essential transports into zone (**interlock**) |
| `LS-P-CREW` | **Mass casualty environ triage** | temporary widen non‑clinical zones modestly vs preserve OR suites—ethics logged |

Formal training text can grow per game; identifiers stay stable.

---

## Related docs

- Sensors — habitability modality and products (`../sensors/sensor-data-architecture-pipeline-and-truth-layers.md`)
- Authorization — habitat critical controls tier (`../../../computer/authority/authorization.md`)
- Degraded modes — preserved domains (`../../../computer/operations/degraded-modes.md`)
- Network topology — dual‑homed critical nodes (`../../../computer/network-topology.md`)

### Deferred simulation depth

- Fine‑graded water chemistry / mass‑balance games
- Class‑specific manifold one‑lines and deck maps
- Microgravity / variable‑G adjunct life‑support (**non‑canon‑critical** unless mission demands)

These do not block using this architecture as the supervisory contract.
