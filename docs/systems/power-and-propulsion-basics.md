# Power and Propulsion Basics (v0)

This page is a first-pass model for the "talked about in the show" energy chain, with a bias toward plausible engineering framing.

## High-level chain

1. store reactants (matter fuel and antimatter fuel)
2. meter reactants into the main reactor
3. extract usable energy and convert to plasma/electrical forms
4. distribute energy to propulsion and ship systems
5. fall back to fusion when main reactor is unavailable

## Main reactor concept

In Star Trek framing, the warp core is the central high-density power source where matter and antimatter react in controlled conditions.

For simulation purposes:

- treat the core as a controlled energy conversion plant
- model separate matter and antimatter feed rates
- expose reactor stability and output as explicit variables
- require active control loops to avoid runaway conditions

### Dilithium role in reactor control (v0 interpretation)

In this repository model, dilithium is treated as a controlled reaction-moderation medium inside the main-core interaction assembly.

Key point:

- dilithium is not the primary energy source
- matter and antimatter feed throughput still determines gross power potential
- dilithium helps make the reaction interface more controllable and less noisy

Engineering effect (modeled):

- couples extreme interaction flux into a more manageable plasma-generation path
- reduces stochastic variation in conversion behavior at comparable throughput
- improves achievable stability margin for a given power setpoint

Practical consequence:

- with healthy, correctly tuned dilithium geometry, the same commanded output needs less aggressive correction effort
- with degraded crystal condition or poor tuning, thermal noise and control burden rise quickly

### How warp plasma is produced (engineering model)

Treat warp plasma production as a staged energy-conversion pipeline, not a single reaction chamber output.

1. **reactant metering and injection**
   - matter and antimatter are metered into bounded feed envelopes
   - injection timing is phase-controlled to keep reaction interface geometry inside safe target bands

2. **primary energy release zone**
   - controlled matter/antimatter interaction releases extreme energy density
   - immediate local field control prevents uncontrolled expansion of the reaction zone

3. **plasma generation and pickup**
   - released energy is coupled into a confined working plasma stream
   - stream properties are shaped to target mass flow and specific plasma energy based on commanded operating mode

4. **plasma conditioning stage**
   - conditioning hardware smooths transients, rejects off-spec states, and normalizes stream profile
   - only conditioned plasma is admitted to main distribution trunks and direct-consumer feeds

5. **distribution admission control**
   - EPS and direct-plasma consumers receive metered fractions under local interlock limits
   - any off-spec excursion is diverted to dump or recapture paths before it can propagate ship-wide

### Why the core appears simple but is not simple

The visible warp core assembly is only the operator-facing shell around multiple containment layers.

Containment is achieved by stacked protections, not one "strong wall":

1. **field containment layer**
   - primary confinement fields shape and isolate the reaction and plasma corridors
   - fast field regulators continuously correct drift and suppress instability growth

2. **flow and isolation layer**
   - fast valves and sectional isolation points segment the core and nearby trunks
   - isolation triggers in milliseconds on divergence, overtemperature, or line breach signatures

3. **structural and shielding layer**
   - hardened materials and radiation shielding absorb residual flux that escapes ideal field paths
   - reactor compartment geometry is built to steer failure energy away from inhabited zones

4. **thermal rejection layer**
   - dedicated heat transport paths remove continuous high loads from core and conditioning equipment
   - thermal limits are treated as hard safety constraints, not advisory values

5. **automation and supervisory layer**
   - high-rate control loops handle stabilization continuously
   - human operators set intent and limits, while automation enforces microsecond-to-millisecond corrections

Practical safety rule:

- crew survival does not depend on never having faults
- it depends on rapid detection, segmentation, and down-mode before faults cascade

### Reactant stream phasing (phase coil model)

In this model, matter and antimatter streams are treated as confined flowing columns with oscillatory geometry.

- each stream can widen/thin cyclically as confinement forces and mutual interaction effects compete
- the effective reaction interface depends on the relative phase of both streams at the injection/meeting point
- phase coils are control elements that tune stream oscillation amplitude, phase, and timing

Working assumption:

- smaller, tightly controlled interface area gives more predictable and efficient conversion
- wider interface area increases side interactions, parasitic heating, and instability risk

This gives a practical tuning axis:

- **efficiency mode**: tighter phase alignment, narrower interface, lower thermal noise
- **throughput/aggressive mode**: broader interface, higher stress, higher cooling demand

For safety, direct phase-coil tuning should be strongly automated and generally inaccessible without elevated privileges.

#### Phase-coil command to interface-area model (v1 simulation)

Operators and automation command a **normalized phase quality** `q_φ ∈ [0, 1]` (dimensionless composite of alignment, jitter, and amplitude envelope) rather than raw coil volts.

Define a **relative interface area index** `A_rel ≥ 0` (1.0 = nominal design target at the current throughput class):

- `A_rel = A_min + (A_max - A_min) * (1 - q_φ)^γ`

with **v1 defaults** `A_min = 0.82`, `A_max = 1.45`, `γ = 1.7` (tunable per ship class).

**Conversion efficiency proxy** (peaked around `A_rel ≈ 1.0`):

- `η_core = η_peak - β_A * (A_rel - 1)^2 - β_φ * (1 - q_φ)`

with **starter defaults** `η_peak = 1.00` (relative scale), `β_A = 0.55`, `β_φ = 0.15`. Clamp `η_core` to `[0.55, 1.00]` for stability.

**Parasitic heating proxy** (drives thermal loop stress):

- `Q_para = Q_0 + k_A * max(0, A_rel - 1)^2 + k_φ * (1 - q_φ)^2`

where `Q_0` is baseline parasitic at the chosen throughput and `k_A`, `k_φ` are positive constants chosen so **phase mistakes heat the core faster than they add useful power**.

Fast loops update `q_φ` hundreds of times per second; human commands adjust **setpoint targets** and **envelopes**, not instantaneous coil states.

**Operator surfaces:** `q_φ`, `A_rel`, and intermix margins appear on engineering **Reactor Diagnostic** workflows and the `REACTOR_SUPER_STATE` product—not as raw numbers on the Main Engineering systems table (“pool table”) by default. See `docs/devices/consoles-and-io.md` (Engineering station surfaces).

#### Physical interface vs estimated area vs control index `A_rel` (v1)

The reaction zone is **not** a flat circular disk with uniform density. Treat it as a **stochastic overlap volume**: confined matter and antimatter streams meet in a corridor where local annihilation/reaction intensity follows something like a **density–density product** (or an equivalent energy-deposition proxy) spread in radius and along the stream axis—visually, a **blurred ellipsoid or coaxial Gaussian-like envelope**, not a machinist’s washer.

We deliberately separate three layers so simulation, sensors, and LCARS stay honest:

| Layer | What it is | Role |
| --- | --- | --- |
| **Physical** | 3D reaction-rate density field `ρ_react(x)` in the meeting corridor | Ground truth for the model; never fully imaged at full resolution |
| **Estimated** | Fused **`A_eff`** (effective interface measure) and spread indices `σ_r`, `σ_z`, eccentricity `ε` | What diagnostics + estimators believe right now, with uncertainty |
| **Control index** | **`A_rel`** normalized to class baseline at current throughput | What fast loops and operators use for envelopes, η/Q proxies, and interlocks |

**Effective area (estimation target, not a caliper measurement):**

Define a reference reaction intensity `ρ_ref` (class baseline at nominal throughput). Let `ρ_peak` be the peak of the current estimated field (or peak of a surrogate reconstructed from observables). An **iso-intensity contour** at fraction `f` (v1 default **`f = e^{-1/2}`**, i.e. ~39% of peak—same spirit as a Gaussian half-max contour) encloses volume `V_f`. The **raw effective area** is:

- `A_eff_raw = ∫_{ρ ≥ f·ρ_peak} dA_⊥` — area of the cross-section orthogonal to the mean stream axis inside that contour (implementation may use discrete sensor bins).

Normalize to the class nominal at this throughput class:

- `A_eff = A_eff_raw / A_nom(throughput_class)`

Spread indices come from **second moments** of the same surrogate field (or from coherence-length and jitter spectra when tomography is degraded):

- `σ_r²`, `σ_z²` from moment integrals; **`ε`** from eccentricity of the transverse distribution.

**What we actually measure (indirect observables):**

- injector phase encoders and coil drive telemetry (commanded vs achieved)
- field-harmonic probes and containment fluctuation spectra
- local pickup/neutronic proxies along the reaction corridor (not a camera image)
- plasma conditioning transients correlated with interface widening

No instrument returns “disk diameter = 12.4 cm.” Estimators **fuse** redundant channels with **confidence weights** (see sensor trust below) into `A_eff`, `σ_r`, `σ_z`, and `q_φ` components.

**`q_φ` (phase quality) composition (v1):**

`q_φ` is a **unitless score**, not a single sensor. Typical contributors (weights tunable per class):

- `q_align` — phase offset error between streams vs target (wrapped phase, small-error quadratic penalty)
- `q_jit` — high-frequency jitter power in coil and pickup bands vs envelope
- `q_amp` — oscillation amplitude of stream envelope vs target (too wide hurts controllability)

Example fusion: `q_φ = clamp(w_a·q_align + w_j·q_jit + w_m·q_amp, 0, 1)` with defaults near equal weights.

**Two paths for `A_rel` (why the earlier formula still exists):**

1. **Plant / fast-loop path (forward model):** actuators → achieved `q_φ` → **`A_rel_pred = A_min + (A_max - A_min)(1 - q_φ)^γ`** for predictive control and feedforward. This is the algebraic map already used in v1 simulation.
2. **Observation / supervisory path:** fused **`A_eff`** → **`A_rel_obs = A_eff`** (same normalization) published in `REACTOR_SUPER_STATE`.

Supervisory logic compares `A_rel_obs` to `A_rel_pred`. **Disagreement** beyond a confidence-scaled threshold (`|A_rel_obs - A_rel_pred| > Δ_A( confidence )`) widens safety margins, reduces ramp authority, and may force L2 diagnostics—without pretending we measured a perfect circle.

When interface observability drops (sensor disagreement, dropout, post-shock), the computer does **not** assume “6σ geometry.” It applies **conservative bounds**: use the **upper confidence bound** of `A_eff` for thermal risk and the **lower bound** of `q_φ` for control authority—same philosophy as `sensor-data-architecture-pipeline-and-truth-layers.md` (conservative fusion, never average away a breach).

**“Precision” in this repo (not manufacturing 6σ on a disk):**

- **Geometric 6σ** on a literal reaction disk is **not** claimed; the zone is fuzzy and time-varying.
- **Process capability** applies to **staying inside declared envelopes** on **`A_rel`, `q_φ`, and margins** over a sliding window `T` (for example 30 s cruise), conditioned on sensor **confidence ≥ c_min**.
- **Tail risk** is handled by **margin states** (stability, thermal, control authority) and **hard interlocks**, not by demanding deterministic point geometry.
- **Random variation** is **process noise** in the estimator; fast loops track filtered state with bounded actuation; safety gates use **worst-case plausible** spread when confidence is low.

**LCARS honesty:** the pit console may label **“interface area index”** for `A_rel`; tooltips or L2+ diagnostics can show **`σ_r`, `σ_z`, ε`** and **`A_rel_obs` vs `A_rel_pred` disagreement** when the operator needs to see *why* the computer is nervous—without exposing raw coil voltages.

### Reaction control architecture (how we actually control it)

Reactor control uses layered closed loops with strict interlocks.

Control objective:

- meet commanded power output
- maintain stability and thermal margins
- avoid abrupt interface-area growth and containment stress

#### Main control actuators

- matter feed metering valves
- antimatter feed metering valves
- phase-coil amplitude and timing controls
- dilithium articulation and bias-field controls
- dilithium thermal conditioning controls
- confinement field strength and geometry regulators
- plasma conditioning and routing regulators

#### Core control loops

1. **throughput loop**
   - tracks commanded output by coordinating matter and antimatter feed rates
   - enforces bounded ramp rates to prevent step-shock behavior

2. **intermix balance loop**
   - maintains target intermix ratio within safe operating band
   - corrects small inventory or injector asymmetries before they amplify

3. **phase and interface loop**
   - tunes relative phase to hold reaction interface area near target envelope
   - suppresses divergence trends that correlate with parasitic heating

4. **containment quality loop**
   - regulates field shape and strength to preserve confinement margin
   - escalates quickly on fluctuation spikes or localized instability signatures

5. **thermal loop**
   - constrains throughput and phase aggressiveness to preserve thermal headroom
   - schedules recovery windows when prolonged high-load operation reduces margin

6. **dilithium conditioning loop**
   - holds crystal assembly inside target thermal and field-bias envelopes
   - compensates for drift so moderation behavior remains predictable under load

#### Supervisory logic

Above the fast loops, supervisory logic continuously:

- computes safe setpoint envelopes from current stability, thermal, and sensor-confidence state
- rejects or rewrites unsafe operator requests into staged intermediate setpoints
- verifies contingency authority exists before allowing aggressive transitions

#### Redundant computer cores in reactor control

Reactor control should assume dual-core computer redundancy with deterministic cycle matching.

Operational behavior:

- one core has current command-dispatch authority for reactor actuators
- peer core runs the same control cycle in hot-standby validation mode
- both consume identical sequenced telemetry and maintain synchronized control state

Graceful failover requirement:

- if dispatch core faults or diverges, standby core takes dispatch authority using last committed cycle state
- transition should be bounded and should not introduce actuator step discontinuities
- while transfer occurs, non-critical command admission is briefly paused and critical stabilization loops continue

During planned maintenance:

- perform controlled role swap under stable operating conditions
- verify state/checkpoint parity before and after swap
- keep repaired core in hot-standby so both cores remain current

#### Engineering-hull tertiary core in reactor scenarios

For Galaxy-class style operation, include a third engineering-hull core as tertiary fallback.

Reactor-control use:

- tertiary core receives continuous replicated reactor state, model parameters, and recent control history
- it validates safety envelopes at lower duty during nominal dual-primary operation
- on loss of both primary-hull dispatch paths, tertiary core is promoted for critical control continuity

Promotion behavior:

- transfer is bounded but typically slower than primary-pair failover
- reactor stabilization and containment loops are prioritized first
- non-critical compute loads remain curtailed until control coherence is fully re-established

So the tertiary core is best modeled as emergency full-capability backup with recovery-priority constraints, not as permanently low-capacity hardware.

#### Interlock and trip philosophy

Interlocks are designed to prevent cascade, not just report it.

- soft interlocks cap output growth and force plateau behavior
- hard interlocks isolate sections and trigger automatic down-mode
- emergency trips initiate controlled shutdown when containment boundary risk is detected

Operator control remains high-level by default: intent and constraints are human, micro-control is automated.

#### Dilithium-specific diagnostics focus

Diagnostics should track:

- crystal lattice integrity indicators (crack growth, defect density trend)
- moderation gain drift versus baseline calibration
- thermal gradient across crystal assembly
- field-bias actuator headroom and jitter

If dilithium health or controllability drops below threshold, supervisory logic should reduce allowed output envelope before core-wide instability appears.

### Intermix ratio: what it is, how it is controlled, what it does

Define intermix ratio as:

- `r_intermix = m_dot_a / m_dot_m`

Where:

- `m_dot_a` is antimatter feed rate
- `m_dot_m` is matter feed rate

In practical terms, intermix ratio is the reactor's reactant balance setting.

It is not the only control variable, but it strongly influences conversion efficiency, thermal stress, and control effort.

#### How the computer controls intermix ratio

Intermix is controlled by coordinated feed metering, not by one standalone dial.

Primary method:

- paired metering valve commands for matter and antimatter injectors
- injector-flow feedback from redundant sensors
- ratio control loop that holds `r_intermix` near target while throughput loop tracks total requested output

Supervisory safeguards:

- ratio targets are bounded by operating mode and current margins
- rapid ratio swings are rate-limited to avoid interface instability
- ratio commands are auto-adjusted if thermal or containment margins tighten

Fallback behavior:

- if one feed path loses confidence, reactor drops to conservative mode with reduced envelope
- high-risk power-increase requests are denied until ratio observability is restored

#### What intermix ratio does to reactor behavior

At a fixed total throughput:

- near-target balance usually gives best conversion efficiency and lowest control burden
- off-target ratio increases unreacted inventory handling load and local thermal stress
- sustained offset can force higher corrective action from phase and containment loops

At increasing total throughput:

- even small ratio errors become more costly and can shrink stability/thermal margins faster
- the system tends to prioritize safe balance over peak output when risk trends rise

Operationally, intermix ratio acts like a "quality of burn" control, while throughput acts like "quantity of power."  
Safe high performance requires both to stay inside coordinated envelopes.

### Reactor control software envelopes (v1)

Supervisory software wraps both **intermix ratio** and **plasma specific energy proxies** (enthalpy-like `h_plasma` used in telemetry and safety gates) in explicit bands so automation and humans share one contract.

#### Intermix ratio `r_intermix`

Let `r_nom` be the mode’s balanced target (often near `1.0` in normalized mass-flow units).

- **Cruise / nominal:** allow `r_intermix ∈ [0.97 r_nom, 1.03 r_nom]`
- **High-demand / sprint (mission-gated):** widen slightly to `[0.94 r_nom, 1.06 r_nom]` only if thermal and containment margins exceed policy gates
- **Rate limits:** `|dr/dt| ≤ r_dot_max` with default `r_dot_max` = **0.02 r_nom / s** under automation (scaled down when margins shrink)

Hard stops outside `[r_hard_min, r_hard_max]` (ship-class constants, typically **0.88–1.12** of `r_nom`) trigger **immediate capped metering**, not negotiation.

#### Plasma specific energy `h_plasma`

Treat `h_plasma` as a **conditioned plasma enthalpy proxy** exiting the core conditioning stage.

- software maintains `h_plasma ∈ [h_min(M), h_max(M)]` where `M` is degraded mode / posture
- **rate limit:** `|dh/dt| ≤ h_dot_max` unless executing a pre-approved staged ramp recipe
- pairing constraint: at given reactor throughput, `(m_dot_plasma, h_plasma)` must stay on the **admissible manifold** produced by the throughput and thermal loops (see propulsion doc P/C relationship)

**Override semantics:** widening these envelopes for maintenance or battle damage requires the same **override class** as other reactor-limit edits; **hard containment bands stay non-overridable** per `docs/computer/authority/authorization.md`.

## Matter fuel storage and mix policy (v1)

Use hydrogen isotopes as the matter-side stock:

### Baseline (fleet default)

- **Deuterium-only** is the normal operating assumption for inventory accounting, storage plumbing, and simulation defaults.
- Intermix ratio targets and throughput models assume deuterium as the matter stream unless a mission profile explicitly enables a blend.

### Optional tritium blend (mission profile)

Some missions enable **controlled tritium addition** to the matter feed for short high-output or thermal-margin-favorable regimes (for example sprint acceleration windows, cold-start recovery aids).

Rules:

- declare `f_T_max` (atomic fraction of tritium in the hydrogen feed) in the mission packet; typical allowed range is **`0` to `0.12`**, never silent at ship-wide scale.
- tritium is tracked as a **separate inventory line** with its own decay/loss model (simplified v1: optional slow inventory bleed to represent handling loss).
- when `f_T > 0`, reactor supervision automatically **tightens thermal surveillance** and may reduce maximum ramp rate even if peak efficiency improves.
- return to **deuterium-only** for routine cruise to simplify logistics; blend modes are workload, not “free performance.”

Why this split matters for design:

- aligns with fusion fuel-cycle intuition
- keeps long-endurance logistics mostly single-species
- still allows scripted missions to differ without forking the whole reactor model

## Antimatter sourcing and storage (v0 assumption)

Treat antimatter as scarce and expensive:

- produced in specialized breeder/factory systems with high energy cost
- stored in dedicated magnetic containment vessels
- transferred through tightly controlled feed systems

Model implications:

- antimatter inventory should be a strategic constraint
- containment quality should affect risk and maintenance burden
- transfer operations should have strict permission gates

## Breeder reactor role and v1 production model

In this doc set, breeder circuits are **strategic infrastructure** that refill antimatter inventory over long horizons. They are not drop-in replacements for the main core and do not remove scarcity constraints.

### Abstract v1 representation

Model three knobs only:

1. **breeder utilization** `u_b ∈ [0, 1]` (how hard the ship or facility is pushing production)
2. **effective breeder efficiency** `η_b` (composite: particle handling, recovery, cooling headroom)
3. **maximum sustained fill rate** `R_max` (inventory units per hour at full utilization under nominal conditions)

### Throughput

- **Nominal production rate:** `R = u_b * η_b * R_max`
- **Cooldown / thermal stall:** if heat rejection or grid capacity drops, supervisory logic reduces `u_b` automatically before safety trips.

### Energy cost (gameplay budget)

Breeding is expensive in **gross electrical and thermal budget**, not magic:

- define a **specific breeding cost** `k_b` (units: ship power × time per inventory unit produced at reference efficiency).
- instantaneous draw: `P_breed ≈ k_b * dInv/dt + P_b_idle`
- `P_b_idle` covers cryo pumps, containment magnets, housekeeping.

**v1 default magnitudes (tunable constants for simulation):**

- `k_b` is set so refilling **1% of ship’s nominal antimatter magazine** from empty under ideal conditions takes **many hours of full breeder commitment** at fusion/auxiliary power, not minutes.
- `η_b` degrades measurably under **M2+** ship modes or when **thermal margin** is low; production may pause.

### Operational constraints

- breeder paths are usually **curtailed in M3** (survival shedding) unless an explicit policy exception flags “replenish before lifeboat departure.”
- breeder operations increase **observability and radiated signature** in the simplified strategic model: optional mission modifier, not hard physics here.

This stays deliberately shy of detailed particle stacks while still constraining logistics and power allocation in code.

## Backup fusion reactors

Backup fusion provides resilient baseline power:

- supports life support, control systems, and critical operations
- allows partial mission capability during main reactor outage
- typically insufficient for peak warp-demand scenarios

Simulation behavior to include:

- startup delay and ramp profile
- reduced power budget under backup-only mode
- automatic load shedding for non-critical systems

## Power distribution model (starter)

Represent distribution as two linked layers:

- **plasma layer** for high-power transport to major subsystems
- **electrical/service layer** for conventional loads and electronics

## Warp plasma and EPS (v0 detail)

Treat warp plasma as an energy-carrying working fluid generated from main reactor output and conditioned for ship distribution.

In this model:

- EPS does not carry the full main-core stream
- EPS siphons controlled fractions into distribution trunks
- local regulators meter flow at each branch to prevent line instability

### EPS architecture

Use a hierarchical network:

1. **primary trunks**
   - heavily shielded conduits from core region toward major sections

2. **secondary trunks**
   - sectional distribution channels feeding decks/zones

3. **branch feeds**
   - local feeds to specific devices or manifold assemblies

4. **return/dump paths**
   - safe disposal or recapture routes for off-spec plasma

### EPS topology (sectional radial-ring hybrid)

Treat the EPS as a **sectional radial-ring** graph rather than a pure tree or pure mesh.

Topology layers, from core outward:

1. **radial primary spokes**
   - small number of heavily shielded primary trunks leave the core region toward each major hull volume (saucer, engineering, nacelles, mission payload bays)
   - spokes are paired so each major volume has at least two independent primary feeds from physically separated core taps

2. **sectional rings (loop feeds)**
   - within each hull volume, secondary trunks form closed loops connecting that volume's distribution nodes
   - every distribution node sits on a ring with two reachable directions back toward a primary spoke
   - this is the classic "loop feed" pattern used in real-world critical power distribution and shipboard buses

3. **cross-tie conduits**
   - adjacent sectional rings are joined by sectional cross-ties with isolation valves at both ends
   - cross-ties stay normally throttled or closed during nominal operation and are commanded open by EPS supervisor when re-routing is required
   - they prevent a damaged ring from stranding the section if both of its primary spokes are also degraded

4. **branch feeds**
   - short radial drops from sectional rings down to local EPS manifolds and direct-consumer interfaces
   - branches are intentionally simple (single-path) because the sectional ring above already provides redundancy

5. **dedicated direct-plasma trunks**
   - warp propulsion, deflector, transporter power, and other surge-capable mission systems get their own paired primary trunks from the core
   - these trunks bypass the sectional rings entirely so heavy direct consumers do not perturb general distribution
   - they are isolated from each other so a deflector fault cannot propagate into the warp feed

6. **return/dump network**
   - a parallel low-pressure return/dump network mirrors the primary topology so off-spec plasma can be diverted from any segment without back-pressuring neighbors

Why this pattern:

- pure tree topology is cheap but a single trunk failure blacks out an entire branch
- pure mesh is maximally robust but unmanageable for a high-energy plasma medium where every junction is a thermal/containment liability
- radial-ring hybrid keeps junction count bounded while guaranteeing every distribution node has at least two paths to a healthy primary

### EPS re-routing behavior

Re-routing is automated, hierarchical, and bounded. EPS supervisor (running on the redundant computer cores under Class A scheduling) treats the live conduit graph as the source of truth.

#### Continuous (nominal) behavior

- every sectional ring node publishes pressure, flow, temperature, and interlock health at fast cadence
- supervisor maintains a "preferred path" assignment per node based on segment health, available headroom, and expected demand
- preferred paths are recomputed continuously but actuator changes are rate-limited to avoid valve thrash

#### On segment fault (millisecond-scale containment)

1. local sectional regulators detect breach, divergence, or interlock trip
2. fast-acting isolation valves close at both ends of the faulted segment within milliseconds
3. ring topology absorbs the loss because each downstream node still has a second path back to a primary spoke
4. supervisor receives reduced-graph state and confirms the new path assignments meet downstream demand

#### On primary spoke loss (seconds-scale redistribution)

1. affected sectional ring is now fed from only one primary tap on its far side
2. supervisor opens cross-ties to neighboring sections to share load through their healthy spokes
3. reactor throughput loop is informed of the constrained path so it does not push a setpoint the surviving graph cannot deliver
4. non-critical loads in the affected sections are throttled or shed to keep direct-consumer trunks intact

#### On graph degradation beyond redundancy budget

1. supervisor declares EPS-local severity escalation to the ship-level mode arbiter (see `docs/computer/operations/mode-transitions.md`)
2. class-based load shedding follows the priority tiers below and the shedding policy in `docs/computer/operations/degraded-modes.md`
3. direct-plasma consumers are protected last, with deflector/warp interfaces holding minimum survival envelopes

#### Operator-facing behavior

- bridge and engineering see a live EPS graph view with current path assignments, isolated segments, and shed loads
- automatic re-routing is announced as a posture event with cause code, not as silent reconfiguration
- manual route overrides are possible but require elevated authority and pass through the same supervisor safety checks (see `docs/computer/authority/overrides-and-lockouts.md`)

### Direct-plasma consumers

High-demand systems can consume plasma more directly through dedicated controlled feeds:

- warp propulsion interfaces
- deflector systems
- transporter power sections
- other surge-capable mission systems

These paths should have stricter interlocks, isolation valves, and fault-response logic than ordinary branch circuits.

### EPS manifolds

Smaller systems should not take raw high-energy plasma directly.

EPS manifolds are modeled as local conversion units that:

- accept controlled plasma input
- convert to regulated electrical output and local service power
- include buffering and protection for transient events
- expose health telemetry for diagnostics

Think of them as distributed micro power plants embedded through the ship.

### EPS manifold conversion efficiency and thermal loss (v1)

Each manifold converts admitted plasma power `P_plasma_in` into regulated electrical bus power `P_elec` and waste heat `Q_waste`.

**Nominal conversion efficiency** (mid-life, good maintenance):

- `η_conv_nom = 0.84` so `P_elec = η_conv * P_plasma_in`

**Health scaling:** `η_conv = η_conv_nom - δ_health - δ_thermal_headroom` with clamps `[0.72, 0.86]` until faulted below service minimum.

**Waste heat split** to feed thermal models:

- `Q_waste = P_plasma_in * (1 - η_conv) + κ_par * P_plasma_in`
- **v1 default** `κ_par = 0.035` (parasitic and distribution analog)

Optionally add a small **quadratic stiffness** term when research wants I²R-like behavior: `+ κ_2 * (P_plasma_in / P_ref)^2` with `P_ref` the manifold rated power (keep `κ_2` small so linear term dominates at cruise).

Manifolds must publish **measured** `η_conv` and `Q_waste` estimates; the supervisory stack compares against predicted envelopes.

### EPS segment isolation: automatic vs command-gated (v1)

| Situation | Isolation timing | Authority |
| --- | --- | --- |
| Breach, acute overpressure, runaway heating, or confirmed leak signature on a segment | **Automatic** (millisecond valve closure) | EPS fast interlock, no human in the loop |
| Phase instability or off-spec plasma approaching segment that would back-propagate to core conditioner | **Automatic** conditional hold (soft chop) then isolate if trend persists | Supervisor; announces cause code |
| Loss of redundancy on a ring (second path still viable) | **Automatic reroute** without isolating healthy segments | EPS supervisor |
| Opening or closing **cross-ties** that change which hull sections share fault current | **Automatic** within policy graph; **notify** ops immediately | Supervisor |
| Cutting the **last** healthy primary spoke into a inhabited volume | **Command-gated** (watch officer or above + engineering acknowledgment) unless M3/M4 automatic survival rules force it | Human affirmation recorded in audit |
| Preemptive isolate of a **direct-plasma trunk** (warp/deflector/transporter) | **Command-gated** for routine ops; **automatic** on hard interlock trip | Trip path is automatic; schedule-only work is gated |
| Whole-ring intentional blackout for maintenance | **Command-gated** with written procedure id | Planner checks alternate paths and life-support |

**Principle:** **life-first and cascade prevention** are automatic; **strategic load placement** that could mission-kill without immediate safety yield is visible to the chain of command.

## Hazard and safety posture

Plasma distribution is inherently dangerous.  
Design assumptions should prioritize containment and survivability over elegance.

### Safety design requirements

- **redundant paths**: no single conduit failure should black out critical zones
- **modular sections**: damaged conduit segments can be isolated quickly
- **self-regulation**: local control loops enforce pressure/flow limits
- **fault containment**: automatic bulkheads and valve isolation on line breach
- **diagnostic clarity**: every segment reports status and fault signatures
- **maintainability**: replaceable modules and standardized interfaces
- **reactor phase safeguards**: stream phase divergence triggers automatic down-mode before unstable interface growth

### Operational behavior

- line anomalies trigger automatic down-moding before manual intervention
- critical loads are preserved via priority routing and load shedding elsewhere
- emergency purge paths are preferred over uncontrolled overpressure events

Use priority tiers:

1. safety-critical
2. mission-critical
3. comfort/non-critical

## Reactor stability and thermal safety evaluation (v0)

The computer treats reactor safety as a continuous state-estimation problem.

It does not rely on one sensor or one threshold.  
It fuses multiple fast telemetry streams into stability and thermal margins that are checked before and during every high-energy command.

### Key telemetry inputs

- matter and antimatter feed rates (`m_dot_m`, `m_dot_a`)
- reactant stream phase alignment and divergence
- inferred reaction interface area index
- plasma mass flow and specific energy proxies
- containment field quality and fluctuation amplitude
- local and distributed thermal loads (core, injectors, transfer paths, heat rejection loop)
- valve/regulator positions and response lag

### Sensor trust and diagnostics cycle

Prediction quality is only as good as sensor quality, so telemetry is always paired with sensor-confidence tracking.

For each critical sensor channel, maintain:

- current health score (quality, noise, drift, dropout rate)
- calibration age and last calibration result
- redundancy group membership and peer agreement score
- fault flags (stuck, lagging, implausible jump, saturation)

#### Continuous validation (normal operation)

During normal operation, the computer continuously:

1. compares redundant sensors measuring the same state
2. checks values against physics-consistency constraints (for example energy and flow balance)
3. rejects outliers that violate rate-of-change or plausibility envelopes
4. updates confidence weights used by estimators and prediction models

This means the safety model is weighted by trust, not by raw sensor count.

#### Scheduled and event-driven diagnostics

Diagnostics should run on two rhythms:

- **scheduled cycle**: periodic built-in self-test, calibration check, and drift estimation
- **event-driven cycle**: immediate diagnostic burst after anomalies, shock events, maintenance, or sensor disagreement spikes

Required outputs from each diagnostic cycle:

- pass/degraded/fail status per sensor channel
- updated confidence and calibration offsets
- maintenance recommendation and urgency class
- whether operating envelope must be temporarily reduced

#### Safety behavior when sensor confidence drops

If confidence in critical channels degrades:

1. tighten command safety limits and ramp rates
2. require stronger agreement from remaining trusted channels
3. increase use of conservative default models
4. block high-risk commands if minimum observability is not met
5. move to controlled down-mode if safe state cannot be verified

The system should prefer reduced performance over uncertain high-energy operation.

### Diagnostic levels (reactor and plasma operations)

Use a four-level diagnostic model so operators can request the right depth quickly.

### Ship-wide standard vs subsystem detail

Diagnostic levels should be interpreted as both:

- **ship-wide semantic standard**: L1 always means rapid health sweep, L2 integrity, L3 stress readiness, L4 certification depth
- **subsystem-specific execution profile**: each system defines what exact checks satisfy that level

This keeps command language consistent while preserving engineering realism across very different hardware domains.

Operational rule:

- command authority and UI should expose one common level vocabulary ship-wide
- each subsystem owner publishes its own level checklists, timing expectations, and pass criteria
- safety policy can require minimum level by command class and current risk posture

#### Level 1 diagnostic (L1): rapid health sweep

Purpose: fast go/no-go confidence check during routine ops.

Covers:

- sensor availability, freshness, and confidence minima
- major actuator responsiveness (valves, regulators, phase-coil control path)
- gross margin checks (stability, thermal, containment) against alert thresholds
- active fault and lockout summary
- redundancy posture (any critical channel currently single-threaded)

Behavior:

- non-intrusive and low-latency
- safe to run frequently, including during sustained operation
- reports pass/degraded/fail with top-priority remediation prompts

#### Level 2 diagnostic (L2): subsystem integrity check

Purpose: verify model fidelity and control-loop quality after anomalies or maintenance.

Covers:

- deeper sensor drift and cross-channel disagreement analysis
- actuator lag, hysteresis, and control authority margin verification
- thermal transport and heat rejection performance against expected response curves
- EPS trunk and high-demand feed interlock health
- short-horizon prediction residuals (model vs observed behavior)

Behavior:

- moderate duration
- may temporarily cap aggressive ramps while tests execute
- suitable after fault recovery or before high-demand mission phases

#### Level 3 diagnostic (L3): stress and contingency readiness

Purpose: confirm resilient behavior under elevated demand and partial failures.

Covers:

- controlled step/ramp response tests across reactor and plasma paths
- failover and isolation path verification for selected fault scenarios
- load-shedding policy execution checks by priority tier
- protection trigger validation (down-mode and emergency boundaries)
- audit and operator-feedback path completeness

Behavior:

- intrusive and planned
- requires command approval window
- may constrain propulsion envelope during execution

#### Level 4 diagnostic (L4): maintenance-depth certification

Purpose: maximum-depth verification after major repair, refit, or unresolved recurrent faults.

Covers:

- full calibration suite and sensor/actuator recertification
- broad contingency matrix replay (including multiple concurrent degradations)
- validation of baseline model parameters and safety thresholds
- restart and recovery sequence validation from protected states
- sign-off artifacts for engineering records

Behavior:

- long-duration and high-overhead
- usually performed docked or in protected operating conditions
- required before restoring full unrestricted reactor envelope after major work

#### Practical operations rule

- run **L1** continuously or on short cadence
- schedule **L2** after anomaly events and routinely by watch cycle
- run **L3** before missions expecting sustained high-demand regimes
- reserve **L4** for post-refit, major repair, or recurring unresolved instability

### What diagnostics check most often

In routine operation, diagnostic suites prioritize early indicators of instability rather than waiting for hard failures.

Common checks include:

- sensor drift, dropout bursts, stale timestamps, and cross-sensor disagreement
- metering valve response lag, overshoot, stiction, and repeatability loss
- phase-coil timing jitter, actuator saturation, and divergence correction demand
- containment field noise growth, regulator duty-cycle creep, and localized weak sectors
- injector balance mismatch between matter and antimatter feed paths
- plasma conditioning quality (off-spec transients, oscillation, impurity signatures)
- EPS interlock health, isolation valve readiness, and branch pressure/flow anomalies
- thermal loop performance (hotspot growth rate, cooling loop delay, reduced rejection capacity)
- control-loop residual error trends and rising control authority consumption
- command/telemetry path latency spikes that can destabilize fast control loops

### Most common failure points (v0 ranking)

These are common in high-energy systems because they combine high stress, fast dynamics, and many components.

1. **sensor quality degradation**
   - gradual drift or intermittent dropouts create false confidence or delayed corrections

2. **metering and injector wear**
   - small flow asymmetries accumulate and push intermix and interface geometry out of optimal envelope

3. **phase-control instability**
   - timing jitter and correction saturation can rapidly expand effective reaction interface area

4. **thermal rejection bottlenecks**
   - heat transport lag and exchanger degradation reduce safe sustained output before other limits are obvious

5. **containment regulator stress**
   - regulators operating near limits too long are more likely to miss fast transients

6. **isolation/interlock readiness decay**
   - a subsystem may be healthy in nominal mode but fail to isolate quickly when faulted

7. **distribution-side disturbances**
   - downstream EPS anomalies can reflect back as upstream instability if not segmented early

8. **software/control-path timing faults**
   - latency spikes, queue congestion, or stale state can invalidate assumptions in fast loops

### Why these are "common"

Most high-risk events are not single catastrophic breaks.  
They are cascades from small degradations that diagnostics failed to catch early.

Design intent is to detect trend-level warning signs well before hard trip conditions appear.

### Core derived indicators

Use a small set of derived indicators for policy and automation:

1. **stability margin**
   - remaining distance to modeled instability boundary based on phase divergence, interface growth, and containment quality

2. **thermal margin**
   - remaining headroom before any protected zone reaches thermal or heat-flux limit

3. **control authority margin**
   - ability of actuators (valves, phase coils, routing controllers) to still correct deviations quickly enough

4. **prediction horizon risk**
   - short-horizon forecast of whether current trend crosses safety boundaries if no correction is made

### Safety gate behavior for requested power changes

Before executing a reactor-impacting command, verifier/planner runs:

1. **steady-state feasibility check**
   - can requested output be sustained within stability and thermal margins

2. **transition feasibility check**
   - can system move from current state to requested state with bounded ramp rates and no predicted overshoot

3. **contingency feasibility check**
   - if one expected correction path fails, does alternate control authority remain

If any check fails, command is denied, down-scoped, or split into safer intermediate setpoints.

### Thermal dynamics handling model

Use a control-oriented heat model:

- heat generation terms tied to throughput, phase misalignment, and confinement inefficiency
- heat transport terms through coolant and structure with modeled delay
- heat rejection capacity as a hard bounded sink, not infinite

Operationally:

- when thermal margin is shrinking, computer prefers early power flattening over late emergency cuts
- aggressive ramps are only allowed when projected thermal recovery slope remains positive
- prolonged high-demand operation requires explicit thermal recovery windows

### Protective actions (ordered)

When trend risk rises, automation escalates in order:

1. adjust phase and feed rates within normal envelope
2. cap output growth and hold temporary plateau
3. shed non-critical downstream loads
4. reroute thermal and plasma paths to cooler sections
5. force reactor down-mode and isolate risky segments
6. trigger emergency shutdown if containment boundary is threatened

### Operator-facing safety contract

For any denied or altered command, computer should report:

- limiting factor (stability, thermal, control authority, or fault lockout)
- current margin and minimum required margin
- proposed safe alternative setpoint or ramp profile
- expected retry window and required remediation

## Computer integration hooks

Each major power component should publish:

- current output capacity
- stability margin
- fuel/antifuel inventory
- fault state and maintenance flags

And should accept commands for:

- mode changes
- output caps
- emergency shutdown
- restart sequences

## Example operation: commanded warp increase

This sequence describes a typical "increase warp factor" request moving through computer authority, reactor control, and plasma distribution.

1. **Command intake and identity binding**
   - helm or command console submits requested warp setpoint
   - command envelope includes operator identity, console trust level, and current control authority scope

2. **Authorization and transfer checks**
   - policy engine confirms actor is authorized for propulsion command scope
   - control-transfer state is validated if authority recently changed stations
   - lockout or override posture is evaluated before continuing

3. **Safety and feasibility verification**
   - verifier checks requested warp change against current reactor stability margin, thermal margin, and fault state
   - planner estimates required power increase, plasma routing changes, and deflector/coil retune burden
   - if margins are insufficient, command is denied or auto-rewritten to a safe intermediate setpoint

4. **Reactor throughput staging**
   - matter and antimatter feed ramps are increased along bounded ramp curves, not step-changed
   - phase-coil control tightens stream alignment while interface area is kept inside stability envelope
   - fast loops watch divergence, parasitic heating, and containment quality in real time

5. **Primary plasma redistribution**
   - EPS primary trunks receive revised allocation targets
   - high-demand direct-plasma consumers (warp interfaces, deflector) get staged increases with local interlock checks
   - non-critical branch budgets may be reduced proactively to preserve critical headroom

6. **Propulsion geometry retune**
   - nacelle coil groups are rephased to match new bubble demand
   - symmetry and drift correction loops tighten thresholds as demand rises
   - deflector preconditioning level is increased per the warp-demand power curve (see `docs/systems/groups/propulsion/warp-geometry-and-coils.md`, deflector load scaling) to keep forward boundary stable at higher regime

7. **Closed-loop confirmation**
   - computer waits for convergence across reactor, plasma, coil, and deflector telemetry windows
   - if stable, command transitions to sustained mode and reports achieved warp state
   - if unstable trend is detected, system down-modes automatically before manual intervention

8. **Audit and recoverability**
   - all decisions (allow, deny, override, auto-downmode) are recorded with policy/rule ids
   - partial-failure handling preserves critical loads and isolates damaged segments before retry paths are considered

Related computer-side references:

- `docs/computer/commands/lifecycle.md`
- `docs/computer/authority/authorization.md`
- `docs/computer/authority/control-transfer.md`
- `docs/computer/authority/overrides-and-lockouts.md`

## Power generation subsystem pages

Finer-grained systems docs (injection paths, thermal architecture, fusion vs breeder roles):

- `docs/systems/groups/power-generation/matter-antimatter-fuel-injection.md`
- `docs/systems/groups/power-generation/thermal-management-and-cooling.md`
- `docs/systems/groups/power-generation/fusion-and-breeder-plants.md`
- `docs/systems/groups/power-generation/cryo-and-magnetic-plant-bus.md`
- `docs/systems/groups/propulsion/impulse-fusion-electric-and-plasma-routing.md`

## Intentionally deferred topics

These are deferred until the base model is stable:

- detailed warp field physics
- subspace-specific mechanisms
- advanced exotic particle handling paths

See `docs/reference/physics-assumptions.md` for the minimal assumptions currently in scope.

For nacelle geometry, coil behavior, and deflector coupling detail, see `docs/systems/groups/propulsion/warp-geometry-and-coils.md`.
