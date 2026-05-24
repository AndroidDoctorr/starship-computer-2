# Terminology and Vocabulary

Use this glossary for standardized language across docs and code.

| Term | Working definition | Notes |
| --- | --- | --- |
| Computer Core | The primary computational authority for ship-wide coordination and control. | Project center of gravity |
| Service | A defined capability exposed by the computer to clients/subsystems. | May be local or distributed |
| Subsystem | A ship function domain (for example propulsion, tactical, life support). | Secondary to computer model |
| Interface Contract | The stable schema and behavior rules for command/telemetry exchange. | Should be testable |
| Degraded Mode | Operation under reduced compute, sensor, or network availability. | Must be specified explicitly |
| Operator Intent | User-level objective interpreted into executable system actions. | Requires guardrails |
| Safety Envelope | Hard boundaries that prevent unsafe or destructive actions. | Applies across systems |
| Command Envelope | The normalized command object that flows through verification and execution. | Includes source, target, params, auth metadata |
| Control Transfer | Reassigning active command authority or interface context to another console/device. | Must remain policy-checked and auditable |
| Lockout | Policy-based temporary or persistent restriction of functions, devices, users, or areas. | Can be targeted at multiple scopes |
| LCARS Runtime | Adaptive UI orchestration layer that composes workflow surfaces from templates, policy state, and live ship context. | More than a styling/component library |
| Command Criticality Class | Policy-derived risk class (`C0` to `C3`) indicating potential operational/safety impact of a command in current context. | Used to determine auth strength, confirmations, and override constraints |
| Matter Fuel | Matter-side reactant stock for high-output reactor operations. | v0 assumes hydrogen isotope based fuels |
| Antimatter Breeder Chain | Infrastructure used to produce and prepare antimatter fuel inventory. | Modeled by throughput, cost, and safety constraints |
| Containment Integrity | Quality/state measure of antimatter storage and transfer safety. | Operational risk metric |
| Load Shedding | Automatic reduction of non-critical power consumption in constrained modes. | Common in backup fusion operation |
| Warp Plasma | Conditioned high-energy plasma used as a primary shipboard energy transport medium. | Routed through EPS for major loads |
| EPS (Electro-Plasma System) | Conduit and control network that distributes regulated plasma fractions through the ship. | Includes trunks, branches, and control hardware |
| EPS Manifold | Local conversion/regulation assembly that turns plasma input into stable electrical/service power. | Protects smaller downstream systems |
| Warp Coil Segment | Individually controlled field-generating element within a nacelle assembly. | Total field is the superposition of many segments |
| Intermix Ratio | Ratio of antimatter feed rate to matter feed rate at the core (`r_intermix`). | Affects conversion behavior and thermal loading |
| Specific Plasma Energy | Energy content per unit plasma mass (`h_plasma`). | Higher values imply hotter plasma and lower mass flow at fixed power |
| Thermal Margin | Available heat rejection headroom before protective down-mode is required. | Core limiter for high-performance operation |
| Phase Coil (reactor context) | Control element that adjusts oscillation timing/shape of confined reactant streams. | Used to manage reaction interface geometry |
| Dilithium Assembly | Reactor component that moderates/extensively conditions the interaction flux into a controllable plasma-generation path. | Not modeled as the primary fuel source |
| Reactant Interface Area | Effective contact surface where matter and antimatter streams interact. | Smaller area is generally more controllable and thermally stable |
| Effective Interface Area (`A_eff`) | Fused estimate of reaction-zone cross-section from spread observables (iso-contour or moment-based), normalized to class nominal—not a directly imaged flat disk. | Feeds `A_rel_obs`; see `power-and-propulsion-basics.md` interface layers |
| Interface Spread Indices (`σ_r`, `σ_z`, `ε`) | Second-moment / eccentricity descriptors of the reaction envelope; explain “blurred” interface vs a crisp circle. | Shown on L2+ reactor diagnostics when observability allows |
| Diagnostic Level (L1-L4) | Standardized depth tier for system diagnostics, from rapid health sweep to maintenance-depth certification. | Ship-wide semantics in `../computer/operations/diagnostics.md`; used to choose speed vs thoroughness and operational intrusiveness |
| Diagnostic Profile | Subsystem-specific checklist and pass criteria implementing each diagnostic level. | Registry and reactor/fuel/cryo/sensor detail in `../computer/operations/diagnostics.md` |
| Diagnostics posture | LCARS exception mode where tactical/sensor workflows may subscribe to raw `OBS` streams instead of fused `TRACK` products. | Normal ops use tracks; engineering sensor diagnostics use posture per `diagnostics.md` |
| `DIAG_RUN_STATUS` | Published product summarizing an active or completed diagnostic run (level, profile, per-check results, envelope recommendation). | See `../computer/operations/diagnostics.md` |
| Resource Profile | Declared minimum, nominal, and maximum needs for a resource dimension. | Used by allocator for throttle/shed decisions |
| Factory Baseline | Signed default configuration shipped with hardware/system profile. | Target state for factory reset |
| Offline Bootstrap Config | Limited manual config path available under constrained or unpowered conditions. | Must not grant high-risk operational authority alone |
| EPS Sectional Ring | Closed loop of secondary plasma trunks within a hull volume that gives every distribution node two paths back to a primary spoke. | Loop-feed pattern, not a tree branch |
| Cross-tie Conduit | Normally throttled or closed plasma link between adjacent sectional rings, opened under supervisor command for re-routing. | Prevents stranding when a ring loses both primary spokes |
| Direct-Plasma Trunk | Dedicated paired trunk from the core to a high-demand consumer (warp, deflector, transporter), bypassing sectional rings. | Isolated from EPS distribution to avoid cross-coupling |
| Optical Data Network (ODN) | Fiber-based shipboard backbone running counter-rotating rings around each hull volume with inter-hull cross-ties. | Tier 1 of computer network topology |
| Control Fabric | Dedicated deterministic real-time data fabric reserved for Class A safety-critical traffic. | Data-side analogue of direct-plasma trunks |
| Section Fabric | Switched data fabric within a hull section, dual-uplinked into the ODN backbone. | Tier 2 of computer network topology |
| Pattern Buffer | High-assurance slot holding matter-stream data between acquisition and emit, with TTL and custody metadata. | Finite capacity; not archival storage |
| Transport Session | End-to-end transport attempt with session id, interlock vector, and audited state transitions. | Drives verifier and telemetry |
| Transport Interlock Vector | Computed snapshot of shields, weapons bus, posture, EPS headroom, and remote clearance gating transport phases. | Must be evaluated before `SCAN`/`EMIT` |
| Shield Transport Window | Time-bounded, mutually authenticated lowering/harmonic coordination allowing transport through otherwise blocked shield arcs. | Logged; rate-limited; not silent bypass |
| FIRE_SYNC | Harmonic mode where own combat shields and phaser-class emitters are coordinated for firing through the grid with bounded breach risk. | Tactical + shield controller agreement required |
| Weapons EMC Regime | Scalar/tier of electromagnetically noisy weapon activity (`QUIET`, `CHARGE`, `DISCHARGE`, `LAUNCH`, `BATTLE_NOISE`) used to gate transport and sensitive sensors. | Published for subscribers |
| Sensor Observation (`OBS`) | Normalized single-instrument or single-channel sample with calibration and fault flags, before cross-subsystem fusion. | See `systems/groups/sensors/sensor-data-architecture-pipeline-and-truth-layers.md` |
| Sensor Product (`PROD`) | Derived estimate or summary produced by fusion/estimation from one or more observations (for example zone environment roll-up, reactor supervisory state). | Subscribable; carries confidence |
| Track | Time-extended hypothesis about an entity with confidence, source mixture, and lifecycle (coast vs update). | Tactical consumers subscribe to tracks, not always raw feeds |
| Truth Layer (T0–T3) | Informal stacking from raw observation through subsystem fusion to mission world model; higher layers invalidate when lower trust drops. | UI may badge layer for operator judgment |
| Sensor Posture Tier | Product availability/rate class tied to M3-style survival posture (`SURVIVE` / `OPERATE` / `EXPLORE` analogues). | Shedding lowers rate; does not silent-zero without flag |
| Presence-Class Product | Occupancy summary without default individual tracking (`PRES_ZONE_CLASS`, chokepoint flow). | See `systems/groups/sensors/personnel-locating-and-privacy.md` |
| Ethical Logging Mode | Declared posture (`ROUTINE`, `SECURITY_EMERGENCY`, `MEDICAL_TRIAGE`, `INVESTIGATION`) governing identified locating fidelity and retention. | Auto-expires; dual auth for investigation |
| Sensor Retention Tier | Storage posture for sensor data: **T-hot** ring, **T-warm** incident, **T-cold** archive. | See `sensor-retention-replay-evidence-and-fleet-tracks.md` |
| Schema Registry Epoch | Fleet catalog + ship overlay revision for `obs.` / `prod.` / `track.` wire contracts. | MAJOR bumps are breaking; see `sensor-schema-registry.md` |
| Simulation Fidelity Class | Implementation depth for a modality family (**F0** stub through **F4** fleet-correlated). | Profile **P0–P3** in `sensor-simulation-fidelity-tiers.md` |
| Pressure Zone (`PZ`) | Smallest habitat unit for soft isolation / airflow reshaping without implying full hull breach segregation. | See `systems/groups/life-support/life-support-architecture-procedures-and-supervision.md` |
| Habitat Island (`HI`) | One or more PZs sharing balancing capacity (scrub/BTU borrow contracts). | Redundancy proof uses `HI_BALANCE_MARGIN` style telemetry |
| Habitat Survivability Floor | Policy-defined environmental minima the computer may enforce regardless of comfort consent. | Distinct from discretionary comfort envelopes |
| Mobility Graph | Ship-wide graph of turbolift stops, walk segments, and shaft edges used for access policy and routing. | Shared by lifts, walking directions, and security overlays |
| Turbolift Trip Intent | Policy-approved request to travel to a stop; input to traffic supervisor for car assignment and segment reservations. | Distinct from raw voice/LCARS intake |
| Shaft Segment Reservation | Time-bounded exclusive (or spaced) occupancy token for a vertical shaft segment. | Primary collision-avoidance mechanism |
| Engineering Systems Table | Large tactile LCARS/spatial workflow surface in Main Engineering; crew nickname **pool table**. Default: sectional topology and damage-control routing, not millisecond reactor loops. | See `devices/consoles-and-io.md` |
| REACTOR_SUPER_STATE | Fused engineering product carrying reactor margins, intermix band, phase lock quality (`q_φ`), interface area index (`A_rel`), and related supervisory fields. | Sub-100ms class; feeds LCARS reactor workflows |
