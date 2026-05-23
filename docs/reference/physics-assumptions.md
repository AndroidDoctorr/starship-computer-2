# Physics Assumptions

This document captures only the minimum physics extensions needed to make the simulation model coherent.

Goal: stay as close as possible to known physics while allowing limited future-tech behavior.

## Baseline policy

- keep standard modern physics unless a requirement forces a change
- each non-standard assumption must have clear simulation value
- prefer "engineering extension" over "new magic law"

## Assumptions in scope (v0)

1. **High-density magnetic confinement at ship scale**
   - assume practical magnetic containment systems far beyond current engineering
   - does not change fundamental electromagnetism, only achievable field control and reliability

2. **Industrial antimatter production and handling**
   - assume energy infrastructure and manufacturing techniques that make antimatter production feasible at strategic scales
   - antimatter remains expensive and hazardous, not trivial

3. **Stable reactor materials under extreme flux**
   - assume advanced structural and shielding materials with much higher radiation and thermal resilience than current alloys
   - no new force required, just material science far beyond today

4. **Ultra-fast, high-assurance control systems**
   - assume control hardware/software can maintain safe closed-loop behavior for high-energy reactors with very low latency
   - treated as an engineering maturity jump, not new physics

5. **Warp-adjacent placeholder assumption**
   - assume there exists a controllable propulsion regime that requires extremely high power and specialized field control
   - detailed mechanism is intentionally deferred until later docs

6. **Warp plasma as an engineered energy medium**
   - assume high-energy plasma can be conditioned and transported through hardened conduits with stable control envelopes
   - local conversion hardware (EPS manifolds) can safely convert plasma input into usable electrical power for smaller loads

7. **Containment-first high-energy infrastructure**
   - assume practical fast isolation valves, field regulators, and automated fault segmentation at ship scale
   - this is an engineering/control capability extension, not a new fundamental force

8. **Distributed coil superposition control for warp geometry**
   - assume many coil segments can be phase-controlled precisely enough to shape a stable field envelope
   - scaling behavior is regime-dependent: near-linear/quadratic at low demand and strongly superlinear near high-demand limits

9. **Deflector and warp-boundary coupling**
   - assume the main deflector can condition the forward boundary environment for safer high-speed field propagation
   - this is treated as a field-control engineering effect, not independent faster-than-light communication or free energy

10. **Oscillatory reactant stream control in the main reactor**
   - assume matter and antimatter feed streams exhibit controllable oscillatory cross-section behavior under confinement
   - assume phase-coil control can tune stream phase/alignment so reaction interface area is actively managed for efficiency and thermal stability

11. **Dilithium-mediated reaction moderation**
   - assume dilithium assemblies can be engineered to couple extreme matter/antimatter interaction flux into a more controllable plasma-generation path
   - treat this as a materials-and-field-control extension, not a conservation-law exemption or free-energy source

12. **Holodeck-class bounded interaction (mechanism-agnostic)**
   - assume programmable holodeck/simulation volumes can present **bounded** mechanical, thermal, and narrative interaction to occupants for entertainment, training, and limited rehabilitation uses
   - **explicitly unspecified:** how imagery or “solidity” is produced; simulators treat output as **safety-enveloped actuation and media** with measurable **power, compute, and cooling** cost, not as a solved theory of holographic matter
   - affected systems: mission payload holodeck docs, allocator facets, medical/training policy hooks

13. **Gridded combat shield projection (harmonics-abstracted)**
   - assume starships can sustain **directionally segmented** protective fields with tunable **harmonic** signatures that interoperate with **own-ship** weapons (`FIRE_SYNC`) and **time-bounded transport windows** under coordinated policy
   - mechanism unspecified; simulation tracks segment state, power, harmonic tokens, and breach—not a full plasma-physics stack
   - affected systems: `tactical-weapons/shields-and-defensive-fields.md`, transporter interlocks, allocator under battle load

## Explicit non-assumptions (for now)

- no unrestricted faster-than-light communication model is defined yet
- no unlimited energy source is assumed
- no violation of conservation laws is assumed in ordinary ship operations
- no detailed subspace mechanics are specified in v0

## Canon-critical speculative tech policy

Some systems (for example replicators and holodeck-class simulation) are central to the setting and future simulation goals.

For those systems:

- speculative mechanisms are allowed
- assumptions must be explicit and minimal
- behavior must remain internally consistent with the rest of the model
- safety and control boundaries must be defined even when mechanism details are incomplete

## Documentation rule

When a new system doc requires additional physics assumptions:

1. add the assumption here
2. keep it minimal
3. note affected systems
4. add any unresolved concerns to `open-questions.md`

For where physics assumptions sit relative to systems vs computer docs, see `documentation-philosophy.md`.

## Propulsion documentation readiness gate

Detailed warp-field mechanism documents (geometry equations beyond scaling laws, subspace models, causal structure) stay **out of scope** until explicitly added to this file.

**Minimum warp-adjacent assumptions that must stay accepted** before propulsion docs go deeper than “power in, safe envelope out” are already captured above as items **5** (controllable high-power propulsion regime placeholder), **6** (EPS/warp plasma as engineered transport medium), **8** (distributed coil superposition for geometry), and **9** (deflector and warp-boundary coupling).

**Optional next layers** (not required for v1 simulation scaffolding): explicit subspace metric toy model, exotic matter budgeting, revised causality rules. Each would become a numbered assumption here with affected-system callouts before any doc pretends they are canonical.
