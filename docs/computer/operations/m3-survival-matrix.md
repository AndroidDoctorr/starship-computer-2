# M3 Survival Command Matrix (v0)

## Purpose

Define which command categories remain executable when the ship is in **M3 Survival** mode.

M3 assumption:

- severe impairment exists (power, compute, thermal, and or network stress)
- ship goal is survival and stabilization, not mission optimization

## Global rules in M3

1. preserve life safety and containment first
2. preserve minimum propulsion control second
3. preserve command continuity and logging third
4. deny or queue everything else by default

Any command not explicitly listed as allowed should be rejected with reason and suggested alternatives.

## Subsystem matrix

| Subsystem | Allowed in M3 | Conditionally allowed in M3 | Denied in M3 |
| --- | --- | --- | --- |
| Power generation and EPS | emergency load shedding, bus isolation, backup fusion start/stop, emergency reactor down-mode, containment stabilization | limited output cap adjustments within safety envelope, narrow restart attempts if thermal margin allows | high-output performance tuning, non-essential bus energizing, broad reconfiguration without safety need |
| Propulsion | attitude hold, drift correction, minimum impulse control, controlled deceleration, emergency stop sequence | short-duration low-warp escape only if containment and thermal margins pass strict checks | sustained high warp, aggressive maneuvering, performance overdrive profiles |
| Flight operations | maintain safe trajectory, hazard-avoidance course update, collision-avoidance autopilot | limited reroute for survival objectives only | routine navigation optimization, mission route planning, discretionary astrometric tasks |
| Sensors | core navigation/safety telemetry, hull/thermal/containment monitoring, fault localization | narrow active scans for immediate threat avoidance | broad-spectrum science scans, high-power survey sweeps, non-essential sensor experiments |
| Life support | atmosphere control, pressure integrity, temperature safety band, medical-environment critical controls | localized comfort relaxations where power budget requires | non-critical comfort customization, discretionary habitat features |
| Command/security | security lockouts, compartment isolation, emergency access control updates, incident logging | scoped override for containment/survival actions only | broad policy edits, non-essential credential administration, discretionary audit queries |
| Communications/data | distress signaling, command/audit replication, minimum internal command path messaging | delayed low-bandwidth mission reporting if resources permit | bulk transfer, non-critical sync jobs, high-volume archival operations |
| Mission payload (replicators/holodecks/etc) | none by default | emergency medical fabrication if explicitly flagged as life-critical and power budget allows | all recreational and non-critical mission payload operations |

Life-support zoning, Allocator coupling, and procedural hooks: `../../systems/groups/life-support/life-support-architecture-procedures-and-supervision.md`.

## Command criticality interaction

In M3, criticality class still applies, but mode rules are stricter:

- `C0`: usually denied
- `C1`: denied unless mapped to explicit survival operation
- `C2`: allowed only within constrained subsystem envelopes
- `C3`: allowed when tied to life safety, containment, or continuity

## Automation and approval model

- pre-approved M3 actions should execute automatically where delay increases risk
- conditional actions require explicit confirmation from authorized operator
- high-risk exceptions require strongest available assurance and enhanced audit

## Exit criteria from M3

M3 can transition to M2 only when:

- power reserve is above minimum sustained threshold
- thermal and containment margins are stable
- command-primary authority is coherent
- minimum inter-zone control communications are restored

## Class and mission profile overlays

The table above is the **fleet baseline**. Two overlays tighten or slightly reshape the **conditional** column without rewriting the whole matrix: **ship class** (how much redundancy exists) and **declared mission profile** (what survival success means this week).

### Ship class tuning

Use three abstract classes for policy files: **small**, **medium**, **large** (map to your hull database).

| Class | Intent | Typical M3 effect |
| --- | --- | --- |
| Small | Few alternate paths; one crew mistake is ship-level | **Tighten** conditionals: require more explicit confirmations, prefer deny over “maybe,” shorten auto-execution windows for pre-approved survival automations, narrow propulsion “low-warp escape” to the strictest thermal and containment checks |
| Medium | Baseline redundancy | Apply the printed matrix as written |
| Large | Segmented hull, redundant buses and cores | **Slightly relax only where redundancy is proven healthy**: allow a few more **automatic** pre-approved stabilizations (for example load shedding waves) when dual supervisory loops agree; still **never** broaden **Allowed** into discretionary mission work |

**Rule:** overlays may add **automation and confirmation burden** on small craft, and **redundancy-gated automation** on large craft. They must **not** mint new discretionary capabilities (holodecks, bulk science, discretionary comms) in M3.

### Mission profile modifiers

Declared in the mission packet and audited when it changes. Each modifier applies on top of class tuning.

| Profile | Effect on M3 policy |
| --- | --- |
| **Hostile / combat posture** | Keep weapons matrix unchanged (survival ≠ offence). Tighten **communications** conditionals that leak emissions if stealth is ordered. Prefer fastest safe containment and drive recovery. |
| **Search and rescue / medical priority** | Expand **mission payload** conditionals only for **life-critical fabrication** paths when power math passes an explicit reserve gate; deny recreational fabrication harder, not softer. |
| **Diplomatic / low collateral** | Tighten **propulsion** and **flight ops** conditionals that create sudden plume or wake hazards near stations; keep security lockouts strict. |
| **Deep space / long endurance** | Tighten **propulsion** escape conditionals toward fuel and reactor preservation when margins are thin; does not remove escape paths, just raises the bar for “short burn now.” |

### Implementation note

Encode overlays through **policy revision** deltas (`modifier ids`) so simulations can prove which rule set applied to each executed command.

## Simulation note

This matrix is a policy baseline; class and mission overlays supply **tunable strictness** without forking the core allow/conditional/deny semantics.  
Per-ship implementation can add stricter limits but should not allow broader action classes in M3 without explicit rationale.
