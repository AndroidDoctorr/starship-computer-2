# Impulse, fusion-electric drive, and plasma routing (v0)

## Purpose

Explain how **sublight propulsion** draws power when the **warp core** is the star of the show: which buses feed which hardware, and why **backup fusion** is the usual partner for **impulse-class** thrust—not a second “mini warp core” in the nacelles.

Canonical deep references:

- plasma distribution and direct trunks: `../../power-and-propulsion-basics.md`
- warp field / coil scaling: `warp-geometry-and-coils.md`
- auxiliary fusion roles: `../power-generation/fusion-and-breeder-plants.md`

## Lore bridge

- **Impulse engines** are how the ship maneuvers in the slow lanes: docking, combat jousting, climbing out of a gravity well on screen.
- Dialogue often treats **fusion** as the workhorse when the **mains** are down—consistent with fusion feeding the **electrical backbone** that still has to push the ship.
- **Warp** is a different budget: high **direct-plasma** trunk demand and nacelle coil geometry—impulse usually is not trying to duplicate that path.

## Real-world physics marriage

| Idea | Trek feel | Engineering stand-in |
| --- | --- | --- |
| Impulse thrust | Big glowing nozzles | Very high-power **reaction drive**: electrical or plasma energy delivered to **acceleration grids / magnetic nozzles** (implementation-agnostic). |
| Energy source | “Auxiliary fusion” | **Fusion modules** produce **steady electricity** and manageable **working-fluid heating**; nothing violates conservation. |
| Why not warp-style plasma for impulse | Budget and control | **Direct M/AM plasma trunks** are optimized for **conditioned warp feed** and major surge consumers—impulse can use **metered fractions** when the core is up, but must survive on **EPS-class electrical drive** when it is not. |
| Specific impulse vs thrust | Trade space | Fiction hand-waves exact numbers; simulation holds **power in → thrust out** with **efficiency curves** and **thermal limits** borrowed from real electric propulsion scaling (more thrust costs more waste heat somewhere). |

We do **not** need a literal chemical rocket equation for v1 if the game models **thrust commands** as **power allocation + thermal margin** with capped acceleration curves.

## Architecture: two feed regimes

### Regime A — Main core healthy (nominal)

- **Impulse drivers** draw primarily from the **ship electrical bus**, which is fed by **EPS manifolds** siphoning from the reactor train (see manifold efficiency in `../../power-and-propulsion-basics.md`).
- Optional **small direct-plasma taps** to impulse stages may exist on heavy classes for surge maneuvers; they remain **interlocked** and never bypass reactor supervision.
- **Warp** continues to prefer **paired direct-plasma trunks** and nacelle feeds as already documented—impulse load should not starve those trunks without allocator policy saying so.

### Regime B — Core offline or capped (fusion-dominant)

- **Fusion plants** shoulder baseload **P_elec** (see `../power-generation/fusion-and-breeder-plants.md`).
- **Impulse** is limited to **fusion electrical budget minus cryo, computing, life support, and magnetic plant** (see `../power-generation/cryo-and-magnetic-plant-bus.md`).
- Thrust slew rates and maximum acceleration are **automatically re-computed** from projected bus stability—this is a clean substitute for “we’re on auxiliary power.”

## Routing summary (computer-facing)

```
[M/AM core + conditioning] ──► EPS / direct-plasma trunks ──► warp, deflector, (optional) impulse surge taps
        │
        └──► manifold network ──► electrical bus ──► impulse drivers, RCS, avionics, lights

[Fusion modules] ───────────► electrical bus ──► (same consumers, derated when core absent)
```

The allocator’s job is to keep **critical path headroom** for whatever posture demands: battle impulse priorities vs **life support** vs **cryo**.

## RCS and attitude (abbreviated)

Treat **reaction control** as a **lower-power cluster** on the same electrical bus (or dedicated micro-buses fused back at ring nodes):

- continuous authority for attitude holds in M3 (aligns with survival matrix expectations)
- **not** a duplicate of impulse thermal physics—usually smaller converters, faster duty cycles, more redundancy

Detailed RCS plumbing can wait for a future doc; impulse inherits the same **margin and shed** rules.

## Failure and degraded-mode behavior

| Condition | Expected behavior |
| --- | --- |
| Core trip, fusion online | Impulse cap to fusion curve; warp unavailable or strictly emergency-only per policy |
| Fusion trip, core online | Impulse may still run from manifold bus; investigate before assuming “full impulse” |
| Both stressed | Allocator sheds non-propulsion; impulse **torque-limited** to protect breakers and coolant |
| Direct-plasma surge path fault | Surge impulse disabled; **electric-only impulse** may remain |

## Computer integration (contracts)

**Publish**

- impulse driver readiness, max sustained thrust index, surge availability, P_elec allocated vs requested, thermal headroom at driver converters

**Accept**

- thrust and attitude commands within verified envelopes (ties to command lifecycle and capability grounding in `../../../computer/interfaces/capability-grounding.md`)

**Audit**

- any transition between **regime A/B** (core contribution vs fusion-dominant) should emit a compact **power routing snapshot** for forensic replay

## Related docs

- `../power-generation/thermal-management-and-cooling.md` — impulse drivers are major heat sources at maneuver tempo
- `../power-generation/cryo-and-magnetic-plant-bus.md` — prerequisites for sustained thrust when core is offline
- `../../../computer/resources/allocation-and-config.md` — class priority when bus contention returns
