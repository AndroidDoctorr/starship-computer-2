# Fusion plants: backup power and antimatter breeding (v0)

## Purpose

Separate **what fusion does on a starship** from **what the matter/antimatter warp core does**. In lore, both exist; in physics, their roles are different **temperature regimes**, **duty cycles**, and **hazard profiles**. This doc is the systems-level marriage of those ideas.

## Lore bridge

- Ships run on **matter/antimatter** for peak power and warp-adjacent plasma production.
- **Fusion** still shows up as **auxiliary** or **impulse-adjacent** vocabulary—engineering talks about fusion plants when the mains are down or when the ship needs **hours-to-days** of steady output.
- **Antimatter replenishment** is a strategic headache; ships rarely “print” unlimited antimatter—the drama is logistics, time, and energy accounting.

## Real-world physics marriage

| Concept | Trek audience hook | Physics intuition |
| --- | --- | --- |
| Backup fusion | “Auxiliary power” | **Controlled D–D / D–T-style** fusion releases energy at rates civil engineering can (with fictional materials) steer into steam-like working fluids or direct converters—**steady baseload**, not the peak of a main core spike. |
| Energy density | Why M/AM matters for warp | **Annihilation** energy per unit mass dwarfs fusion; fusion dwarfs chemical. You use the *right* source for the *right* job. |
| Breeding antimatter | “Antimatter refinery” | Making **antihydrogen-class** fuel costs enormous **input energy** and specialized hardware—fictionally compact, but **not free**. A **fusion-powered industrial chain** is the least hand-wavy placeholder. |
| Neutrons and heat | Why fusion is not cozy | Fusion reactions produce **neutron heating** and activation concerns—modeled as **vault-local heat proxies** and maintenance cycles, not full neutronics in v1. |

## Backup fusion reactors

### Mission role

When the main core is offline, throttled, or unsafe to ramp:

- supply **electrical bus** power for life support, computing, lights, sensors, and **slow** propulsion housekeeping
- maintain **cryogenic plants** and **magnetic plant services** so antimatter storage and main-core restart paths stay safe
- optionally support **limited EPS branch energization** (policy-defined), but not sustained warp-plasma demand

### Architectural pattern (class-agnostic)

Model **one to many** “compact toroidal fusion modules” (tokamak/stellarator analog—do not over-specify). Each module publishes:

- thermal output, electrical output, neutron heating proxy
- coolant coupling state
- startup phase (`cold`, `ramping`, `holding`, `online`, `tripped`)

### Startup and black-start

Fusion is often part of **black-start hierarchy**: smallest reliable source lights control, then larger modules synchronize to the grid. Align narrative with `../../../computer/authority/bootstrap-trust.md`: you do not need infinite trust to *start* fusion, but you do need policy for *who may commit fuel and tritium budget*.

### Degraded modes

In **M2/M3**, fusion may be **the majority of ship power**— Allocator and thermal docs must treat fusion as first-class, not an afterthought.

## Antimatter breeding (shipboard or embarked plant)

This repository’s **v1 breeder model** (rates and power draw) lives in `../../power-and-propulsion-basics.md`. Here is the **systems story** that sits underneath it.

### Why breeding is not “another warp core”

- **Warp core** optimizes **timed reactant delivery, moderation, and plasma conditioning** for propulsion/EPS trunks.
- **Breeder chain** optimizes **throughput of a scarce strategic product** (magnetically confined antimatter inventory) at **lower urgency** than battle maneuvers.

### Canonical functional split

1. **Fusion baseload** supplies the megawatt-to-gigawatt “factory floor” energy budget.
2. **Breeder hardware** (targets, beams, or traps—unspecified) consumes that budget with poor **wall-plug efficiency**—that is the point: scarcity remains real.
3. **Cooling and shielding** are dominant constraints: breeder duty is often **dockyard** or **cruise-economy** pacing, not something you run casually in combat.

### Optional fleet realism knobs

- **Embarked breeder** vs **starbase-only**: many ships only carry storage and small maintenance gear; breeding is a **campaign clock**.
- **Tritium logistics** tie backup fusion, main-core blend policy, and breeder ops together—running everything hot can exhaust **chemical processing headroom** for fuel cycling.

## Safety and maintenance coupling

- Fusion modules: **quench**, **first-wall overtemp**, **coolant loss** → trip to **cooldown**, not heroic override without cost.
- Breeder modules: **containment integrity** shares cultural language with antimatter pods but is **not interchangeable** policy—different failure kits and training.

## Computer integration (contracts)

**Publish**

- per-module P_elec, P_th, readiness, predicted minutes-to-online, trip cause codes, tritium/breeder consumable proxies (abstract inventory)

**Accept**

- connect / disconnect modules to bus
- schedule starts and refit windows
- set breeder utilization `u_b` within fleet limits (see basics doc)

**Gating**

- breeding commands often require **mission packet + engineering + command** overlays; backup fusion start may be looser but still **audited**

## Related docs

- `../../power-and-propulsion-basics.md` — breeder v1 math, EPS, main reactor loops
- `matter-antimatter-fuel-injection.md` — metering paths fusion must support in restart scenarios
- `thermal-management-and-cooling.md` — rejection limits breeder duty cycles
- `cryo-and-magnetic-plant-bus.md` — black-start sequencing before sustained fusion or core restart
- `../propulsion/impulse-fusion-electric-and-plasma-routing.md` — how fusion bus feeds sublight when mains are out
- `../../../computer/resources/allocation-and-config.md` — how bus power is granted under contention
