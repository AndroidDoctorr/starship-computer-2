# Turbolifts and corridor routing (v0)

## Purpose

Describe **internal mobility** on a starship as the computer models it: **who may go where**, **how a requested destination becomes a routed trip**, and **how shaft traffic stays collision-safe**—without treating turbolifts as magic hallways.

Canonical policy references:

- `command-security-architecture.md` — security zones and lockdown
- `guest-access-and-quarters.md` — guest corridor graphs and filtered stops
- `../../../computer/authority/authorization.md` — identity assurance and movement plausibility

## Design stance

- **Authorization** (“may you go there?”) and **traffic management** (“how do we get a car there safely?”) are **separate services** with a clear handoff.
- **Turbolift cars** are **actuator-class devices** with local safety interlocks; the computer issues **trip intents**, cars execute within envelopes.
- **Corridor routing** (walking paths) uses the same **mobility graph** for policy and damage-control overlays, even when no lift is involved.

Real-world analogy: airport **gate credential** (security) plus **surface movement management** (routing/slots)—not “the UI picks a floor and the motor guesses.”

## System decomposition

| Layer | Responsibility | Failure posture |
| --- | --- | --- |
| **Destination policy** | Filter stops by identity, zone grants, alert posture, lockouts | Deny with structured reason; do not queue illegal trips |
| **Traffic supervisor** | Assign car, plan shaft path, reserve segments, arbitrate priority | Hold or reroute; never command conflicting segment occupancy |
| **Car controller** | Door interlocks, motion limits, occupancy, local e-stop | Stop safe in-shaft; report fault upstream |
| **Lobby interface** | LCARS/voice intake, show allowed destinations, trip status | Read-only on destinations policy blocks |

**Rule:** lobby LCARS must not show actionable destinations the verifier would deny—that is a **capability gating** problem, same as engineering LCARS.

## Mobility graph (shared model)

The ship maintains a **mobility graph** used by turbolifts, walking directions, and security overlays:

- **Nodes**: turbolift **stops** (lobbies), corridor junctions, Jefferies access points (optional), compartment boundaries
- **Edges**: walk segments, **shaft segments** (vertical), **transfer links** (horizontal carriage between shafts)
- **Annotations**: zone label, security label, maintenance closure, fire isolation, alert-specific closure

Guest and crew **manifests** attach an allowed **subgraph** (or default ship graph minus explicit denies). Lockdown **subtracts** edges and stops without rebuilding a parallel security system.

### Addressing (device registry)

Turbolift endpoints follow hierarchical addressing (see `../../../computer/commands/addressing.md`):

- `Deck10:Mobility:Turbolift:Lobby07` — lobby panel / call point
- `Deck10:Mobility:Turbolift:Car03` — car actuator
- `Saucer:Mobility:Shaft:Segment12` — shaft segment reservation object (logical device)

## Request flow (end-to-end)

### 1) Intake

Operator states intent via:

- **Lobby LCARS** (touch destination list or keypad)
- **In-car LCARS**
- **Voice** at lobby or in-car (“Turbolift, bridge” / “Computer, bridge”) — normalized to the same command envelope as touch

Attached metadata: source stop id, interface trust tier, session identity reference, timestamp.

### 2) Destination policy (authorization)

Before any car moves, **destination policy** evaluates:

| Check | Outcome if fail |
| --- | --- |
| Identity assurance meets minimum for mobility commands (typically **A0** at lobby with presence, **A1** for voice-only in-car) | Step-up or deny |
| Requested stop exists and is **not closed** (maintenance, damage, fire isolation) | Deny + alternate suggestion if any |
| Stop’s zone label allowed for this identity’s **effective corridor graph** | Deny (“destination not on your manifest”) |
| Active **area lockout** or **alert confinement** | Deny or offer only shelter-route stops |
| **Custody / brig** profiles | Deny operational decks; allow only policy-listed stops |

**Output:** `TRIP_INTENT` with `allowed: true|false`, `destination_stop`, `policy_rule_id`, optional `visible_alternatives[]`.

Voice and LCARS read the same denial strings (see `../../../computer/interfaces/capability-grounding.md`).

### 3) Traffic planning (routing + slots)

Given an **allowed** `TRIP_INTENT`, the **traffic supervisor**:

1. Selects an **available car** (empty or already serving compatible corridor) within service SLA
2. Computes a **path** over shaft segments and transfer links minimizing **time-to-arrival**, not just hop count
3. **Reserves** each shaft segment on a timeline (slot table / token per segment)
4. Inserts **priority** overrides per policy (medical emergency > security > command watch > routine > maintenance)

**Collision avoidance** is **deterministic reservation**, not optimistic driving:

- A shaft segment may host **at most one moving occupancy** per policy window unless the hull class defines **paired counter-rotating cars** with enforced minimum spacing—in that case reservations include **spacing tokens** between cars on the same segment
- Cars publish **position, velocity, door state** at fixed rate; supervisor reconciles reservations vs telemetry; mismatch triggers **hold** or **controlled stop**
- **Transfer nodes** (horizontal between shafts) are single-occupancy unless explicitly dual-lane in registry

This mirrors how EPS routing avoids cross-coupling: you do not “share” a shaft by good intentions.

### 4) Execution

Car controller receives **segment chain + door permissions**:

- lobby doors interlock until car present and aligned
- motion envelope (accel/jerk caps) tighter under damage-control or injured-occupant flag
- **e-stop** and **fire recall** locally honored even if network degrades

### 5) Completion and identity side-effects

On **door open at destination**:

- emit `mobility.turbolift.exit` event (stop id, car id, identity ref, time)
- update **location plausibility** model for authorization (`authorization.md`)
- close segment reservations and free car for next intent

Failed trips (fault, preempted emergency) emit audit with last safe stop.

## What the operator experiences

### Lobby LCARS (typical)

- **Destination list** = policy-filtered stops only (no “grey bridge” tease)
- **ETA band** from supervisor queue depth
- **Posture banner** when alert shrinks the graph (“Engineering access requires escort — contact security”)
- Optional **walking route** pane when lift queue exceeds threshold and walk is permitted

### In-car

- Confirms active destination; allows **add stop** only if policy allows **multi-hop manifests** (crew yes; guests usually no)
- **Emergency medical** soft key raises priority class and may preempt routine traffic (logged)

### Voice

Same pipeline as LCARS: utterance → command envelope → destination policy → traffic supervisor. “Computer, take me to the bridge” is **not** a bypass—it is intake on the nearest trusted interface.

## Priority and preemption

| Priority class | Typical use | Behavior |
| --- | --- | --- |
| **P0 — life safety** | medical emergency, fire recall | Preempt reservations; may command empty car to lobby |
| **P1 — security / command** | intruder containment, watch officer | Next-available car; may block lower tiers temporarily |
| **P2 — routine crew** | normal watch movement | FIFO within class |
| **P3 — guest / morale** | visitors | Served after P0–P2; destinations already filtered |
| **P4 — maintenance** | shaft testing | Only when segment explicitly granted to maintenance lockout holder |

Preemption **always** logs displaced trip ids and issues **re-queue** offers to affected cars.

## Alert posture and lockdown

| State | Mobility effect |
| --- | --- |
| **Normal** | Full graph subject to role/manifest |
| **Yellow alert** | Non-essential stops may hide; engineering/bridge may require **escort flag** on manifest |
| **Red alert** | Guest graph collapses to **suite + shelter route**; crew sees tactical priority; some shafts **fire-isolated** |
| **Area lockout** | Specific stops/edges removed; cars in-shaft finish to nearest **safe lobby** |

Turbolifts do **not** override **custody interlocks** or **secure vault** access—physical doors still fail-secure per zone policy.

## Degraded and offline behavior

When computer cores or networks degrade:

- **Distributed traffic supervisor** on each hull volume may run **last-known graph** with conservative holds
- Cars revert to **lobby manual select** from a **safe subset** of stops (maintenance physical key + local panel)
- **No silent wide manifest**: offline panels cannot grant new zone access; they only service already-local safe stops
- Identity plausibility may **down-scope** sessions if exit events are missing—see authorization continuous validation

Jefferies tubes remain **out-of-band** for trained crew; guests are not routed there by default.

## Guest-specific behavior

Guests see a **smaller destination list** derived from embarkation **corridor graph** (`guest-access-and-quarters.md`):

- G0/G1: guest deck, mess, public recreation, sickbay, holodeck (if reserved), suite
- G2: adds **scheduled** operational stops during grant windows—list **appears** only inside window
- Attempting a forbidden stop via voice yields the same denial as LCARS, not a hidden try

## Computer integration (contracts)

**Publish**

- `mobility.graph.revision` — graph version, closed edges, posture overlays
- `mobility.turbolift.car_state` — per-car position, doors, fault, reservation id
- `mobility.queue.depth` — per lobby / shaft (for ETA)

**Accept**

- `MOBILITY.TRIP_REQUEST` — destination stop, priority hint (validated), source interface metadata
- `MOBILITY.EMERGENCY_RECALL` — P0 paths (policy-gated, audited)

**Audit**

- trip request, policy decision, path reservation ids, completion/cancel/preempt, identity exit events

## Related docs

- `guest-access-and-quarters.md`
- `command-security-architecture.md`
- `../../../devices/device-model.md`
- `../../../computer/commands/lifecycle.md`
- `../../../computer/operations/alert-posture.md`
