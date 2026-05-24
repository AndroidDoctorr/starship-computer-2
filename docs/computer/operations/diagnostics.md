# Diagnostics (v0)

## Purpose

Diagnostics are how the ship computer **knows what it can trust** before it permits high-energy, safety-critical, or mission-critical actions.

They are not a single button or a one-off maintenance ritual. Diagnostics are a **layered observability and verification model**:

1. **Continuous validation** — always-on sensor trust, plausibility, and model-residual tracking during normal operation
2. **Background cycles** — scheduled self-tests and event-driven bursts after anomalies
3. **Operator-requested runs** — explicit **L1–L4** depth tiers invoked from engineering (or automation) when humans need a go/no-go or certification answer
4. **Subsystem Diagnostic Profiles** — domain-specific checklists that implement the same L1–L4 vocabulary for different hardware

Design intent (see also `../../reference/rules-of-thumb.md`):

- **Trend before trip** — catch drift, disagreement, and rising control effort before hard interlocks fire
- **Conservative under uncertainty** — reduce envelopes and block risky commands when observability is insufficient
- **First-class operator surface** — diagnostics are workflow templates on LCARS, not hidden service logs
- **Auditable outcomes** — every run produces machine-readable status suitable for replay and sign-off

## Architecture overview

```mermaid
flowchart TB
  subgraph always_on [Always-on layer]
    CV[Continuous validation]
    ST[Sensor trust scores]
    MR[Model residuals]
  end

  subgraph background [Background layer]
    SC[Scheduled cycles]
    ED[Event-driven bursts]
  end

  subgraph requested [Requested layer]
    OP[Operator L1-L4 run]
    AU[Automation-triggered run]
  end

  subgraph profiles [Execution]
    DP[Diagnostic Profile per subsystem]
  end

  subgraph outputs [Outputs]
    ENV[Envelope and command gates]
    DIAG[DIAG_RUN_STATUS product]
    MAINT[Maintenance recommendations]
  end

  CV --> ST
  ST --> ENV
  MR --> ENV
  SC --> DP
  ED --> DP
  OP --> DP
  AU --> DP
  DP --> DIAG
  DP --> ENV
  DP --> MAINT
```

Three layers feed one **profile executor**. Profiles decide *what* to measure, inject, or step; the computer core decides *whether* the run is allowed, *how intrusive* it may be, and *what changes* to safety envelopes afterward.

## Diagnostic levels (ship-wide standard)

Levels are **semantic**, not interchangeable with “more log verbosity.” The same label must mean the same depth class everywhere on the ship.

| Level | Name | Typical duration | Intrusiveness | Primary question |
| --- | --- | --- | --- | --- |
| **L1** | Rapid health sweep | seconds to low minutes | Non-intrusive; safe under sustained operation | “Are we good to keep doing what we’re doing?” |
| **L2** | Subsystem integrity | minutes | Moderate; may cap ramps during tests | “Do models, sensors, and actuators still agree with reality?” |
| **L3** | Stress and contingency readiness | tens of minutes | High; planned window; may constrain propulsion | “Will this subsystem behave correctly under elevated demand and selected faults?” |
| **L4** | Maintenance-depth certification | hours | Maximum; usually docked or protected conditions | “May we restore full unrestricted envelope after major work?” |

### Level semantics (what each level always means)

#### L1 — rapid health sweep

**Purpose:** fast go/no-go confidence during routine ops.

**Always covers (ship-wide minimum):**

- sensor availability, freshness, and confidence minima
- major actuator path responsiveness (where applicable)
- gross margin checks against alert thresholds
- active fault and lockout summary
- redundancy posture (any critical channel currently single-threaded)

**Behavior:**

- safe to run frequently, including during sustained operation
- reports pass / degraded / fail with top-priority remediation prompts

#### L2 — subsystem integrity

**Purpose:** verify model fidelity and control-loop quality after anomalies, maintenance, or before high-demand phases.

**Always covers (ship-wide minimum):**

- deeper sensor drift and cross-channel disagreement analysis
- actuator lag, hysteresis, and control authority margin verification
- transport-path performance vs expected response curves (thermal, fluid, plasma, or domain equivalent)
- interlock and isolation readiness for high-demand feeds
- short-horizon prediction residuals (model vs observed)

**Behavior:**

- may temporarily cap aggressive ramps while tests execute
- suitable after fault recovery or before sustained high-demand mission phases

#### L3 — stress and contingency readiness

**Purpose:** confirm resilient behavior under elevated demand and partial failures.

**Always covers (ship-wide minimum):**

- controlled step or ramp response tests on critical control paths
- failover and isolation path verification for selected fault scenarios
- load-shedding or priority-tier policy execution checks
- protection trigger validation (down-mode and emergency boundaries)
- audit and operator-feedback path completeness

**Behavior:**

- requires command approval window
- may constrain propulsion or high-energy envelopes during execution

#### L4 — maintenance-depth certification

**Purpose:** maximum-depth verification after major repair, refit, or unresolved recurrent faults.

**Always covers (ship-wide minimum):**

- full calibration suite and sensor/actuator recertification
- broad contingency matrix replay (including concurrent degradations)
- validation of baseline model parameters and safety thresholds
- restart and recovery sequence validation from protected states
- sign-off artifacts for engineering records

**Behavior:**

- long-duration and high-overhead
- required before restoring full unrestricted high-energy envelope after major work

### Practical cadence

| Level | When to run |
| --- | --- |
| **L1** | Continuously or on short cadence; mandatory gate before selected enable sequences (e.g. tank feed after cryo bring-up) |
| **L2** | After anomaly events; routinely by watch cycle; when automation detects sustained model/sensor disagreement |
| **L3** | Before missions expecting sustained high-demand regimes |
| **L4** | Post-refit, major repair, or recurring unresolved instability |

## Diagnostic Profiles

A **Diagnostic Profile** is the subsystem owner’s contract for *how* L1–L4 is implemented: checklist items, timing expectations, pass/fail criteria, and which telemetry products must be published during the run.

Rules:

- **One vocabulary, many profiles** — operators say “run L2 on the warp core”; the reactor profile expands that into concrete steps
- **Profiles are versioned** — profile id + revision ships with class baseline; offline maintenance may stage a newer revision but not silently widen envelopes until online reconciliation
- **Safety policy may require a minimum level** — e.g. high warp-factor staging may require reactor L2 pass within a persistence window
- **Profiles declare intrusiveness class** — planner uses this to decide concurrent operation caps

Profile registry (v0):

| Profile ID | Domain | Detail location |
| --- | --- | --- |
| `DIAG-PWR-REACTOR` | Matter/antimatter reactor and plasma path | [Reactor profile](#profile-diag-pwr-reactor-reactor-and-plasma) below; operator surfaces in `../../devices/consoles-and-io.md` |
| `DIAG-PWR-FUEL` | Matter/antimatter fuel injection and pod legs | [Fuel injection profile](#profile-diag-pwr-fuel-matterantimatter-injection) below; plant detail in `../../systems/groups/power-generation/matter-antimatter-fuel-injection.md` |
| `DIAG-PWR-CRYO` | Cryogenic and magnetic plant bus (CTR, MPB, tank paths) | [Cryo/MPB profile](#profile-diag-pwr-cryo-cryo-and-magnetic-plant-bus) below; `../../systems/groups/power-generation/cryo-and-magnetic-plant-bus.md` |
| `DIAG-PWR-EPS` | EPS distribution, sectional rings, cross-ties | [EPS profile](#profile-diag-pwr-eps-eps-distribution) below (outline) |
| `DIAG-SEN-SUITE` | Sensor ingest, fusion, and diagnostics posture | [Sensor profile](#profile-diag-sen-suite-sensor-suite) below |
| `DIAG-LS-ZONE` | Life-support zones and containment | Outline — `../../systems/groups/life-support/life-support-architecture-procedures-and-supervision.md` |
| `DIAG-TRN-PAD` | Transporter pad and pattern buffer path | Outline — `../../systems/groups/mission-payload/transporters/safety-reliability-and-interlocks.md` |

## Diagnostic run lifecycle

Every requested run (operator or automation) follows the same pipeline:

### 1) Request

Sources:

- LCARS workflow action (primary)
- automation policy (disagreement spike, post-shock, pre-enable gate)
- maintenance tooling at bootstrap **R0** (read-only export; see `../authority/bootstrap-trust.md`)

Request fields (conceptual command envelope):

- `target_address` — subsystem or device scope
- `profile_id` — which Diagnostic Profile to execute
- `level` — `L1` | `L2` | `L3` | `L4`
- `mode` — `interactive` (operator-visible steps) | `background` (minimal UI; used for scheduled L1)
- `justification` — required for L3+ or when posture is Yellow/Red

Canonical action ids (v0):

- `ENG.DIAG.RUN` — start or resume a diagnostic run at declared level
- `ENG.DIAG.ABORT` — controlled abort; profile defines safe halt posture
- `ENG.DIAG.ACK` — operator acknowledges degraded result where policy allows proceed-with-caution

### 2) Policy gate

Verifier checks before planning:

- actor role, assurance tier, and console trust vs requested level
- alert posture and degraded mode (`M0`–`M4`) — L3/L4 may be blocked in deep degradation unless maintenance override
- concurrent lockouts on target scope
- **minimum observability** — if critical sensor channels are failed or untrusted, L2+ may be denied until L1 restores baseline trust
- blast radius — L3/L4 on reactor may require engineering watch or dual authorization per local policy

Default criticality:

| Action | Base class | Notes |
| --- | --- | --- |
| `ENG.DIAG.RUN` L1 | **C1** | Routine operational |
| `ENG.DIAG.RUN` L2 | **C1** | May escalate to **C2** under Yellow/Red or when run caps reactor ramps |
| `ENG.DIAG.RUN` L3 | **C2** | Planned intrusive; explicit confirmation |
| `ENG.DIAG.RUN` L4 | **C2** | Often requires chief engineer or dual auth for envelope restoration coupling |
| `ENG.DIAG.ABORT` | **C1** | Always available to scoped engineering roles during active run |

Read-only diagnostic **views** (no run) are typically **C0** at engineering consoles; **summary tier** views are **C0** at bridge; **public summary** at guest surfaces.

### 3) Plan

Planner selects:

- checklist steps from profile + level
- intrusiveness budget (max ramp cap, forbidden concurrent commands)
- expected duration and timeout behavior
- telemetry products to publish during run (`DIAG_RUN_STATUS`, domain `PROD` streams)

Operator receives a **run plan summary** before execution for L2+ (step count, caps, estimated time).

### 4) Execute

Executor runs profile steps. Step types (composite in real profiles):

| Step kind | Description |
| --- | --- |
| **observe** | Sample telemetry, compare to thresholds |
| **compare_redundant** | Pairwise or N-way sensor agreement |
| **residual** | Model prediction vs observation over short horizon |
| **stimulus** | Small bounded actuator exercise (valve dither, coil timing probe) |
| **step_test** | Controlled ramp or step (L3+) |
| **fault_inject** | Simulated or partial path exercise (L3/L4, highly constrained) |
| **calibrate** | Apply known offset or reference cycle (L2/L4) |

Fast control loops (reactor phase coils, plasma regulators) remain under automation during L1/L2; stimuli are **supervisory-envelope bounded** so executors cannot fight the inner loop.

### 5) Report

Run emits a **`DIAG_RUN_STATUS`** product (see [Telemetry products](#telemetry-products)). Human-facing LCARS shows:

- overall result: `PASS` | `DEGRADED` | `FAIL` | `ABORTED`
- per-check rows with severity
- envelope recommendation: `UNCHANGED` | `REDUCE` | `HOLD` | `RESTORE_CANDIDATE` (L4 only with sign-off workflow)
- maintenance urgency class

### 6) Envelope update

Safety supervisor consumes the report:

- updates command gates (ramp limits, max warp staging, tank feed enables)
- adjusts sensor confidence weights
- may enqueue follow-up run (automation: “L2 requested after disagreement persistence”)
- writes audit record linked to run id

**Prefer reduced performance over uncertain high-energy operation.**

## Continuous validation and background cycles

These run without an operator pressing “diagnose,” but they feed the same trust model as requested runs.

### Per-channel sensor trust record

For each critical sensor channel, maintain:

- current health score (quality, noise, drift, dropout rate)
- calibration age and last calibration result
- redundancy group membership and peer agreement score
- fault flags (stuck, lagging, implausible jump, saturation)

### Continuous validation (normal operation)

During normal operation, the computer continuously:

1. compares redundant sensors measuring the same state
2. checks values against physics-consistency constraints (energy and flow balance, etc.)
3. rejects outliers that violate rate-of-change or plausibility envelopes
4. updates confidence weights used by estimators and prediction models

Safety logic is weighted by **trust**, not raw sensor count.

### Scheduled and event-driven cycles

| Rhythm | Trigger | Typical level |
| --- | --- | --- |
| **Scheduled** | watch timer, maintenance calendar | background **L1** slices; periodic **L2** on long cadence |
| **Event-driven** | anomaly, shock, maintenance completion, disagreement spike | **L1** burst immediately; escalate to **L2** if persistence thresholds met |

Required outputs from each background cycle (same schema as requested runs, possibly abbreviated):

- pass / degraded / fail per affected channel or check group
- updated confidence and calibration offsets
- maintenance recommendation and urgency class
- whether operating envelope must be temporarily reduced

### Safety behavior when confidence drops

If confidence in critical channels degrades:

1. tighten command safety limits and ramp rates
2. require stronger agreement from remaining trusted channels
3. increase use of conservative default models
4. block high-risk commands if minimum observability is not met
5. move to controlled down-mode if safe state cannot be verified

## Operator surfaces and access tiers

Diagnostics are **not** equally available from every LCARS surface.

| Tier | Who / where | Capability |
| --- | --- | --- |
| **Full diagnostic** | Warp core pit rail consoles; engineering wall LCARS at core; composed pool-table workspace with reactor pane | Full **Reactor Diagnostic** workflow (**L1–L4**), live margins, remediation prompts, `ENG.DIAG.*` commands |
| **Engineering summary** | Main engineering systems table default; other engineering stations | EPS topology, isolation, drill-down schematics; reactor **summary** unless workspace composed for core tuning |
| **Bridge summary** | Tactical/ops stacks; MSD | Posture-colored reactor glyph, margin bar, intermix in/out of envelope — **no** L2+ runs, **no** direct phase setpoint control at standard authority |
| **Public summary** | Guest quarters; G2 literacy panes | How to read margin glyphs; EPS summary graph — **read-only** |
| **Blocked** | Guest bundle | Engineering diagnostics above public summary tier **hidden** at UI; verifier would deny regardless |
| **Maintenance port R0** | External maintainer tooling | Read diagnostics, export logs — **no** command enablement |
| **Maintenance override** | Authorized maintainer session | Temporary elevation for diagnostics, repair, recovery — see `../authority/overrides-and-lockouts.md` |
| **Diagnostics posture** | Tactical/sensor workflows (exception) | Raw observation streams and producer debug fields; normal UI uses **tracks** not raw feeds |

Ad-hoc LCARS pages for emergency diagnostics are allowed but must use the same command, auth, and audit contracts as template workflows (`../interfaces/lcars.md`).

Primary device template: `Engineering:Power:WarpCore:ControlUnit01` (`../../reference/data-tables.md`).

## Telemetry products

| Product / stream | Kind | Purpose |
| --- | --- | --- |
| `DIAG_RUN_STATUS` | `PROD` | Active or completed run: level, profile, per-check results, overall outcome, envelope recommendation |
| `DIAG_CHANNEL_HEALTH` | `PROD` | Rolling sensor/actuator trust scores and fault flags (may be scoped to subsystem) |
| `REACTOR_SUPER_STATE` | `PROD` | Reactor supervisory state including margins; diagnostic tooltips at L2+ may expose spread indices — see `../../systems/power-and-propulsion-basics.md` |
| Domain `PROD` streams | `PROD` | Profile-specific published fields during run (e.g. injection leg health, cryo loop readiness) |

Stamping follows the usual ingest contract: `instrument_id`, `ship_time_stamp`, `sequence_no`, confidence class (`../../systems/groups/sensors/sensor-data-architecture-pipeline-and-truth-layers.md`).

Persistence: ring buffer for routine runs; incident archive when result is `FAIL`, envelope was reduced, or posture was Yellow/Red.

## Automated triggers (v0)

Automation may schedule or request runs without operator initiation:

| Condition | Typical response |
| --- | --- |
| Redundant sensor disagreement persistence | background **L1**; request **L2** if unresolved |
| `\|A_rel_obs - A_rel_pred\|` above confidence-scaled threshold | widen margins; request **L2** on reactor profile |
| Flow disagreement on matter/antimatter injection legs | reduce envelope; request **L2** on fuel profile |
| Post-shock or post-maintenance | event-driven **L1** burst; hold high-demand enables until pass |
| Pre-enable gate (e.g. tank feed after cryo bring-up) | require **L1** pass on fuel/cryo profiles |
| Pre–high-warp mission window | policy may require reactor **L2** within N hours |
| Repeated `DEGRADED` L2 results | escalate maintenance urgency; block L4 restoration paths until chief engineer review |

## Interaction with ship state

- **Degraded modes (`M0`–`M4`)** — deeper modes may block L3/L4 and restrict which diagnostic views are available; survival matrix still allows safety telemetry read paths where defined (`degraded-modes.md`, `m3-survival-matrix.md`)
- **Alert posture** — Yellow/Red may require step-up assurance for L2+ runs and tighten concurrent operation caps
- **Command gating** — high-energy commands consult latest diagnostic outcome + continuous trust; stale L2 pass may expire by policy window
- **Allocator** — intrusive runs may register temporary resource reservations (cooling, compute for fusion replay)

---

## Subsystem Diagnostic Profiles (detail)

### Profile: `DIAG-PWR-REACTOR` (reactor and plasma)

**Scope:** matter/antimatter reactor, phase-coil path, dilithium assembly, plasma conditioning, containment regulators, reactor-side EPS spokes.

**Primary surfaces:** pit rail consoles, core wall LCARS (`../../devices/consoles-and-io.md`).

**Key telemetry inputs:**

- matter and antimatter feed rates (`m_dot_m`, `m_dot_a`)
- reactant stream phase alignment and divergence (`q_φ`)
- inferred reaction interface area index (`A_rel`, `A_eff`, spread indices at L2+)
- plasma mass flow and specific energy proxies
- containment field quality and fluctuation amplitude
- thermal loads (core, injectors, transfer paths, heat rejection)
- valve/regulator positions and response lag

#### L1 checks (reactor)

- sensor availability/freshness on all critical channels above profile minimum
- phase-coil control path responsiveness (supervisory probe, not manual coil drive)
- gross stability, thermal, and containment margins vs alert thresholds
- active faults, lockouts, single-threaded redundancy groups
- `REACTOR_SUPER_STATE` publish path healthy

#### L2 checks (reactor)

- all L1 items at deeper thresholds
- sensor drift and cross-channel disagreement trends
- actuator lag/hysteresis on metering valves and regulators
- thermal transport and heat rejection vs expected curves
- EPS trunk and high-demand feed interlock health from reactor node
- short-horizon prediction residuals including `A_rel_obs` vs `A_rel_pred`
- interface spread indices (`σ_r`, `σ_z`, `ε`) when observability allows
- dilithium health indicators: lattice integrity trend, moderation gain drift, thermal gradient, field-bias headroom

#### L3 checks (reactor)

- all L2 items where not superseded by intrusive sequence
- bounded step/ramp response on throughput and intermix envelopes
- selected failover/isolation scenarios (feed leg shed, coil bank degrade)
- load-shedding execution from reactor supervisor
- protection trigger spot-check (soft interlock, hard interlock, emergency trip boundaries)
- operator feedback latency on reactor-impacting commands

#### L4 checks (reactor)

- full L2/L3 matrix at certification thresholds
- complete calibration suite for reactor sensor and actuator groups
- multi-degradation contingency replay
- baseline model parameter validation against signed class profile
- cold/warm restart and recovery sequence from protected states
- engineering sign-off artifact generation

#### Routine priority checks (reactor)

Early instability indicators this profile emphasizes:

- sensor drift, dropout bursts, stale timestamps, cross-sensor disagreement
- metering valve lag, overshoot, stiction, repeatability loss
- phase-coil timing jitter, saturation, divergence correction demand
- containment noise growth, regulator duty-cycle creep, weak sectors
- injector balance mismatch between matter and antimatter paths
- plasma conditioning transients, oscillation, impurity signatures
- EPS interlock health and branch anomalies seen from reactor boundary
- thermal loop hotspot growth, cooling delay, reduced rejection capacity
- control-loop residual trends and rising authority consumption
- command/telemetry latency spikes on fast loops

#### Common failure themes (why L2 matters)

1. sensor quality degradation  
2. metering and injector wear  
3. phase-control instability  
4. thermal rejection bottlenecks  
5. containment regulator stress  
6. isolation/interlock readiness decay  
7. distribution-side disturbances reflecting upstream  
8. control-path timing faults  

See `../../systems/power-and-propulsion-basics.md` for reactor physics and margin definitions.

---

### Profile: `DIAG-PWR-FUEL` (matter/antimatter injection)

**Scope:** storage pod interface, extraction, transport pressure, injection manifolds, ratio coordination with reactor metering.

**Primary surfaces:** engineering fuel-system LCARS (injection group); pre-enable gates coordinated with cryo profile.

#### L1 checks

- redundant flow and pressure sensor freshness and agreement above minimum
- valve/regulator nominal response (bounded exercise)
- transport pressure within envelope; no active isolation on armed paths
- ratio coordinator tracking setpoint without runaway trend
- leak signature monitors quiet (rate-of-change plausibility)

#### L2 checks

- flow disagreement root-cause analysis (sensor fault vs real leak discrimination)
- valve hysteresis and repeatability on matter and antimatter legs separately
- transport field/geometry fault signatures (pressure spike patterns)
- coordination lag vs reactor supervisory demand signal
- pod leg isolation readiness

#### L3 checks

- controlled imbalance injection at bounded deviation (supervised)
- failover: single leg shed, redundant path hold
- automated response validation (halt extraction, isolate pod leg, shed load triggers)

#### L4 checks

- full calibration of injection sensor suite
- end-to-end certification from pod to reactor interface
- contingency matrix including concurrent sensor fault + demand ramp

**Automation link:** flow disagreement → reduce envelope, favor matter-side conservatism, request **L2** (`../../systems/groups/power-generation/matter-antimatter-fuel-injection.md`).

---

### Profile: `DIAG-PWR-CRYO` (cryo and magnetic plant bus)

**Scope:** CTR loops, MPB energization, antimatter topology hold, tank feed interlocks, dilithium thermal coupling paths owned by cryo plant.

**Primary surfaces:** cryo/magnetic engineering LCARS; gating hooks into core restart choreography.

#### L1 checks

- loop temperature and circulation sensor trust
- MPB hold-state verification (topology frozen, no new armed paths)
- CTR circulation running without feed enable
- injector interlock closed until explicitly passed
- ultra-low auxiliary and Tier-0 safety telemetry path alive during black-start sequences

#### L2 checks

- cryo load vs electrical bus capacity during partial energize
- magnetic plant regulator headroom and noise
- thermal crossover to dilithium loop within expected gradient
- valve and circulator response curves

#### L3/L4 checks

- progressive enable sequence replay (MPB partial → fusion online → feed unblocks)
- fault: cryo trip during hold → verify tank feed remains blocked
- L4: full recertification after major cryo or MPB maintenance

**Enable gate:** tank feed remains blocked until injectors pass **L1** on fuel + cryo profiles (`../../systems/groups/power-generation/cryo-and-magnetic-plant-bus.md`).

---

### Profile: `DIAG-PWR-EPS` (EPS distribution)

**Scope:** sectional rings, primary spokes, cross-tie conduits, direct-plasma trunks, isolation valves, node pressure/flow anomalies.

**Outline (v0):**

| Level | Focus |
| --- | --- |
| **L1** | segment status, isolation valve readiness, redundant path availability, gross flow/pressure plausibility |
| **L2** | cross-tie exercise at throttled opening; ring balance; reflection anomalies from downstream loads |
| **L3** | simulated ring loss + cross-tie recovery; load-shed tier propagation |
| **L4** | full sectional matrix certification after major damage repair or refit |

Operator surface: engineering systems table and EPS drill-down panes (`../../devices/consoles-and-io.md`).

---

### Profile: `DIAG-SEN-SUITE` (sensor suite)

**Scope:** ingest pipeline, modality producers, fusion confidence, track formation inputs — not tactical interpretation itself.

**Diagnostics posture** (UI exception): tactical and sensor engineering workflows may subscribe to **`OBS`** streams and producer debug fields; normal tactical UI uses **`TRACK`** products only.

#### L1 checks

- producer heartbeat and sequence continuity per logical stream
- calibration id freshness and saturation flag rates
- cross-modality plausibility on shared observables
- EMC/noise index within band for current posture

#### L2 checks

- redundant instrument disagreement by modality family
- latency SLO compliance per product class
- fusion confidence degradation trends
- stale policy classification audit (`FRESH` / `AGED` / `CONJECTURAL` / `HELD`)

#### L3/L4 checks

- injected test pattern or known reference source replay
- full modality failover matrix
- forensic replay bundle integrity (when Q-044 retention policy lands)

See `../../systems/groups/sensors/sensor-data-architecture-pipeline-and-truth-layers.md` and `sensor-modality-consumer-matrix.md`.

---

## Related docs

- `../../devices/consoles-and-io.md` — where reactor diagnostics appear on LCARS
- `../interfaces/lcars.md` — workflow templates and diagnostic posture UI
- `../authority/authorization.md` — criticality and assurance for diagnostic commands
- `../authority/overrides-and-lockouts.md` — maintenance override
- `../authority/bootstrap-trust.md` — R0 read-only diagnostics
- `../../systems/power-and-propulsion-basics.md` — reactor margins, interface model, dilithium focus
- `../../reference/terminology.md` — Diagnostic Level, Diagnostic Profile, spread indices
- `../../reference/data-tables.md` — templates for profiles and streams
