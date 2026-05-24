# Matter and antimatter fuel injection (v0)

## Purpose

Give simulation and narrative a **shared picture** of how reactants reach the main reactor: metering, timing, redundancy, and computer supervision. This complements the high-level chain in `../../power-and-propulsion-basics.md`.

## Lore bridge (what feels like Trek)

- **Deuterium** is cryogenic ship fuel—tanks, taps, “fuel status” on LCARS.
- **Antimatter** lives in **magnetic containment**; transfers are tense because containment is never optional.
- The **intermix** and **reaction** zones are separate ideas: you meter streams *to* an interface the operator never touches directly.
- **Phase coils** are the reason operators talk about “alignment” instead of grabbing a physical throttle on the reaction itself.

## Real-world physics marriage

The model steals mechanics from real high-energy systems without claiming the warp core is a known Earth machine:

1. **Matter side** behaves like **cryogenic hydrogen logistics**: subcooled liquid or dense gas, pressure-regulated, **mass-flow-controlled** injectors (positive-displacement or choked-orifice semantics in simulation).
2. **Antimatter side** behaves like **stored charged particle inventory in extreme vacuum**, extracted along **magnetically confined transport paths**—analogous in *function* (not detail) to accelerator beamlines and Penning traps, scaled by future-tech assumptions in `../../../reference/physics-assumptions.md`.
3. **Reaction kinetics** are not hand-waved as “magic ratio”: the computer tracks **mass flow, timing, and effective interface geometry** (via phase state) so mistakes produce **heat and unreacted fraction**, not random plot outcomes.

## Matter injection path

### Staging

- **Tank farm → transfer lines → injector cryostat**: lines are vacuum-jacketed; loss is modeled as boil-off and maintenance burden.
- **Tritium blend** (when mission-enabled) joins **downstream of bulk D2 regulation** so inventory accounting stays clean (see matter mix policy in `../../power-and-propulsion-basics.md`).

### Metering actuators

- **Primary pair**: redundant **matter metering valves** per injector leg with independent position and flow feedback.
- **Secondary trim**: fine **orifice actuators** or pulse-width modulated microvalves for fast ratio control (implementation-agnostic).

### Control invariants the computer enforces

- **Bounded ramp rates** on `m_dot_m` to limit thermal shock in injectors and downstream ducts.
- **Minimum flow floor** during sustained operation to avoid **column collapse** (multiphase slugging in lore terms: “stream instability”).
- **Cryostat health** gates: if precool or pressure envelope fails, block high-throughput commands.

## Antimatter injection path

### Containment extraction

Treat storage as **N independent pods** or **long-life bottles**, each with:

- magnetic topology state (healthy / degraded / quarantined)
- leak monitors and discharge interlocks
- **extraction gate** that only opens into a **transport duct** already proven empty and field-paired

### Transport duct

- **Ultra-high vacuum** with **synchronized guiding fields**; any loss spikes a **hard withhold** on further extraction.
- **No “oops” manual path**: human intent selects rates and modes; hardware executes millisecond choreography.

### Meeting geometry

Matter and antimatter **do not meet in the storage geometry**—they meet only inside the reactor’s **designed reaction corridor** after dilithium/moderation stages as described in `../../power-and-propulsion-basics.md`.

## Intermix and timing coupling

Intermix ratio `r_intermix = m_dot_a / m_dot_m` is achieved by **paired metering**, not by a single magic lever.

**Injection timing** relative to phase coils:

- the computer maintains a **phase clock** between matter pulse train, antimatter pulse train (if pulsed), and coil drive
- in **continuous regimes**, “pulse train” collapses to small deliberate dither used for stability—still a scheduling problem the main computer coordinates

## Failure modes (design for drama *and* determinism)

| Signature | Likely cause | Automated response |
| --- | --- | --- |
| Flow disagreement between redundant sensors | sensor fault or real leak | reduce envelope, favor matter-side conservatism, request L2 diagnostics (`DIAG-PWR-FUEL`) |
| Antimatter transport pressure spike | field mismatch or geometry fault | halt extraction, isolate pod leg, shed non-critical load |
| Ratio runaway trend | stuck valve or bad coordinator | cap feeds, execute controlled plateau, alert engineering |
| Cryostat warm-up | cryo plant fault | derate maximum `m_dot_m`, may force fusion-biased power split |

## Computer integration (contracts)

**Publish (telemetry)**

- `m_dot_m`, `m_dot_a`, temperatures, pressures, valve positions, cryostat states, pod health, duct vacuum proxy, phase lock quality

**Accept (commands)**

- flow setpoints and envelopes within supervisory bands (see software envelopes in `../../power-and-propulsion-basics.md`)
- maintenance modes: `purge`, `standby`, `single-string`, `test-flow` (all audit-heavy)

**Authority**

- C2+ for meaningful rate changes; emergency withhold is automatic and logged even when it blocks the captain’s intent

## Related docs

- `../../power-and-propulsion-basics.md` — core loops, intermix definition, phase/interface model
- `fusion-and-breeder-plants.md` — auxiliary fusion energy supporting cryo and magnetic plant loads
- `cryo-and-magnetic-plant-bus.md` — cryo trains and magnet bus sequencing for injectors and storage
- `thermal-management-and-cooling.md` — heat rejection for injectors and moderation hardware
