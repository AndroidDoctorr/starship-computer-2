# Cryogenic and magnetic plant bus (v0)

## Purpose

Document the **support loads** that make the exotic power chain possible—**cryogenics** for fuels and injectors, **magnetics** for antimatter containment and transport, **pumps** and **cryocoolers**—and how they participate in **black-start**: bringing the ship from quiescent interlocks to fusion and, eventually, warp-core readiness.

This is the missing glue between **bootstrap policy** and **reactor restart drama**.

## Lore bridge

- You cannot light the mains if **tanks won’t flow** or **bottles won’t hold**.
- Engineering scrambles over **cryo** and **magnet** panels while the bridge asks for impulse—because those plants are **load hogs** with **strict sequencing**.

## Real-world physics marriage

| Function | Fiction label | Real intuition |
| --- | --- | --- |
| Deuterium handling | Fuel cryo | **Boil-off**, **precool**, **subcooling**—real LH2 systems are never “just a pipe.” |
| Antimatter storage | Magnetic bottles | **High-field superconducting magnets** (with fictional endurance) need **cryogenic support** and **persistent current** supplies—power interruption is a **safety event**, not a UI glitch. |
| Black-start | Sequential boot | Real plants need **critical auxiliaries first**: controls, lube/cool, pumps—here translated to **cryo + magnets + minimal bus**. |

## Plant categories

### Cryogenic train (CTR)

Serves at minimum:

- **bulk deuterium** tank conditioning and transfer chill-down
- **injector cryostats** and **conditioning-stage** thermal shields referenced in `matter-antimatter-fuel-injection.md`
- **helium recovery / liquefaction** loops (abstracted inventory) for magnet cryostats

**States**: `offline`, `circulating`, `tank_cooldown`, `ready`, `degraded_capacity`, `trip`

### Magnetic plant bus (MPB)

Serves at minimum:

- **antimatter pod** electromagnet systems and **extraction gate** topology
- **transport duct** guiding-field modulators (not full warp nacelle power—different service profile)
- selected **fusion magnet** services where they are not self-contained inside the fusion vault

**States**: `discharged`, `ramping`, `holding`, `nominal`, `quench_watch`, `forced_decay`

### Housekeeping cross-ties

- CTR and MPB share **radiator budget** and **electrical priority class** with life support—when thermal margins collapse, magnet holding current may force **curtailment** elsewhere (policy detail, not hard-coded tragedy by default).

## Black-start sequence (generic)

Exact timings are class-specific; **order** is canonical:

1. **R0/R1 trust** establishes local command path (`../../../computer/authority/bootstrap-trust.md`). Hardware stays in **interlock** until flags acknowledge staged boot.
2. **Ultra-low auxiliary** (stored energy modules, critical break-glass battery packs—abstract) runs **Tier-0 compute** and **safety telemetry only**.
3. **MPB partial energize** to **hold** existing antimatter topology without new extraction—**no new armed paths**.
4. **CTR circulation** brings loops to temperature; **tank feed** remains blocked until injectors pass L1 diagnostic (`DIAG-PWR-FUEL` + `DIAG-PWR-CRYO`; see `../../../computer/operations/diagnostics.md`).
5. **First fusion module online** onto the **electrical bus**—now there is **sustained P_elec** for cryo load and magnet holding, not just stored energy.
6. **Progressive enable**: breeder idle by default, impulse caps low, **core restart choreography** begins only when cryo+dilithium+dilithium thermal loops pass gating.

**Simulation requirement:** each step emits a **`black_start_stage` event** with dependency reasons so tests can answer “why are we stuck at 5?”

## Interaction with impulse and warp prep

- **Fusion online + CTR ready** is usually the prerequisite for **meaningful impulse** under core-out conditions (`../propulsion/impulse-fusion-electric-and-plasma-routing.md`).
- **Core restart** may require **MPB extraction tests** at **zero power** (field mapping only)—these are maintenance-class commands with heavy audit.

## Computer integration (contracts)

**Publish**

- CTR and MPB state machines, power draw, thermal draw, time-to-ready estimates, quench or boil-off alarms, “cannot hold antimatter topology” hard flags

**Accept**

- staged enable profiles (`black_start_cruise`, `black_start_combat_reserve`, `dockyard_full_service`)
- explicit **abort** that returns to safest magnet/cryo state without improvising new paths

**Authority**

- early boot stages may allow **engineering-only** transitions; arming extraction paths stays **high criticality** per `../../../computer/authority/authorization.md`

## Related docs

- `matter-antimatter-fuel-injection.md` — injectors consume cryo services directly
- `fusion-and-breeder-plants.md` — fusion is the first sustained bus during core-out boot
- `thermal-management-and-cooling.md` — cryo compressors and magnet leads are major heat movers
- `../propulsion/impulse-fusion-electric-and-plasma-routing.md` — when CTR/MPB readiness gates thrust
- `../../../computer/resources/allocation-and-config.md` — min/nominal/max profiles for CTR/MPB loads
- `../../../computer/authority/bootstrap-trust.md` — trust ladder before automated stages may advance
