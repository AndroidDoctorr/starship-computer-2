# Shields, navigational deflector, and defensive fields (v0)

## Purpose

Model **defensive field systems** so they interoperate with **warp** (navigational deflector), **power** (direct-plasma trunks, thermal), **transporters** (`../transporters/safety-reliability-and-interlocks.md`), and **weapons** (`offensive-weapons-and-fire-control.md`) without hand-waving inconsistent rules.

**Simulation stance:** use **arc vectors**, **power levels**, **harmonic ids**, and **segment health**—not full Maxwell lore.

## Two different systems (do not merge)

| System | Primary job | Main doc cross-link |
| --- | --- | --- |
| **Navigational deflector** | Forward path conditioning for debris, warp-field boundary work, impulse-era hazards | `../../propulsion/warp-geometry-and-coils.md` (power curve `P_def`) |
| **Combat shield grid** | Directional protection against weapons, radiation spikes, some hypervelocity matter | this page |

Both consume **serious power** and may share **logistics** (coolant, plasma taps) but **telemetry and command surfaces stay separate** so failures are debuggable.

### Navigational deflector (recap)

- Fed by **direct-plasma trunk** per `../../../power-and-propulsion-basics.md`.
- Load scales with **warp demand proxy** and **forward environment** factor `f_env` (nebula, weapons debris).
- Overload or thermal trip **does not** imply combat shields are down—it can still **degrade transport** via shared EPS allocator.

## Combat shield grid (architecture)

### Segments and arcs

Model the hull as **N shield segments** (facets), each with:

- **arc label** (for example forward hemisphere, port quarter, ventral band—a ship-class constant table)
- **emitter group id** and **redundancy mates**
- **state**: `OFF`, `STANDBY`, `NOMINAL`, `COMBAT_PUSH`, `FLUCTUATING`, `BREACHED`, `ISOLATED`
- **power draw** and **thermal headroom** coupling
- **harmonic set id** (`H_i`) — opaque token representing tunable field frequencies used for **interop** (weapons, transport windows)

**Combat-rated power** threshold: when segment energy exceeds policy class **`SHIELD_COMBAT_MIN`**, transporter policy treats the arc as **blocking** exterior transport unless a **valid window** is active (see transporter doc).

### Gravitational / structural analog (optional sim knob)

Some classes model **inertial dumping** as a **secondary** shield budget line—it affects **impulse maneuver** coupling but is optional v1.

## Harmonically coordinated effects

### Firing **through** own combat shields (directed energy)

Default **Starfleet-style** assumption: phaser-class beams can engage while combat shields are up because emitters and shield segments share a **synchronized harmonic mode** (`FIRE_SYNC`).

- Entering `FIRE_SYNC` on a bearing requires **fire control** + **shield control** agreement; sloppy sync raises **collapse** risk on adjacent segments (gameplay pressure).
- **Cross-ship** fire does not get this for free—only **local** grid coordination.

### Torpedoes and shield geometry

Torpedo launches often need a **clean path** or **brief aperture**:

- **v1 rule:** torpedo **arm + launch** requests a **micro-window** (`LAUNCH_GAP`) on the exit arc: shields **do not** fully drop; they **reshape** or **lower impedance** for milliseconds with elevated breach risk if hit during gap.
- Alternative policy flag: **tube-specific** shield topology on some classes (always modeled as **timed exposure**, never free invulnerability).

### Shield / transport window (aligned with transporter policy)

Coordinated transport through shield requires:

- matching **`H_i`** tokens exchanged over **authenticated comms**,
- `window_id`, **narrow TTL**, both parties logging **clearance**.

The shield subsystem publishes **`transport_window_active: bool`** and **`window_id`** to the transporter **interlock vector**.

## Deflector vs shield overload (EPS story)

Order of typical **allocator pain** under stress:

1. **Combat shields** at `COMBAT_PUSH` on many arcs
2. **Weapons** banks charging on same trunk neighborhood
3. **Navigational deflector** high demand (warp + environment)
4. **Transporter** surge on shared trunk

The **EPS / thermal supervisor** arbitrates sheds; tactical officer sees **coupled warnings**, not three unrelated bars.

## Failure modes (deterministic)

| Signature | Likely cause | Computer-facing response |
| --- | --- | --- |
| Segment `FLUCTUATING` | damage, emitter desync, harmonic clash | reduce overlapping `FIRE_SYNC`; tighten transport deny on that arc |
| `BREACHED` sector | hit through or harmonic collapse | isolate segment, reroute power, may force **(transport withhold)** on adjacent arcs |
| Nav deflector thermal trip | warp + environment + budget | down-rate warp or deflector; transport may soft-withhold |

## Computer integration (contracts)

**Publish**

- per-segment state, power, harmonic mode, `LAUNCH_GAP` readiness, breach timers
- global `shield_posture` enum consumed by alert overlays

**Accept**

- raise/lower arc caps, enter `FIRE_SYNC`, open coordinated **transport window** (C2+ with tactical + ops policy)
- emergency **drop all** (C3, dual auth, massive audit—last resort)

**Verifier**

- transporter and weapons commands both read **same** segment state snapshot id for the cycle (no races)

## Related docs

- `offensive-weapons-and-fire-control.md`
- `../transporters/safety-reliability-and-interlocks.md`
- `../../../power-and-propulsion-basics.md`
- `../../../../computer/operations/alert-posture.md`
- `../../../../computer/authority/authorization.md`
