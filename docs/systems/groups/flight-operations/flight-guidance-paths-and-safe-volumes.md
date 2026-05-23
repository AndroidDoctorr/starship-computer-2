# Flight guidance: control layers, paths, and safe volumes (v0)

## Purpose

Answer **Q-039** in a simulation-friendly way: how **course**, **manual piloting**, **shuttle dock-in**, **starbase traffic**, and **interstellar plotting** all become **one coherent pipeline** ending in **verified propulsion commands**—whether you are in an **Oberth** shuttle with stick-and-throttle or on the **bridge** laying in a multi-leg voyage.

This is **not** a full astrodynamics textbook. It specifies **roles, data contracts, and safety envelopes** the computer can enforce.

**Upstream / downstream**

- **Flight operations** produce **target motion intent** and **constraint satisfaction** requirements.
- **Propulsion** executes only what passes policy after flight + nav + safety merge (`../propulsion/impulse-fusion-electric-and-plasma-routing.md`, warp docs, RCS when modeled).
- **Control transfer** decides who may command which layer from which console (`../../../computer/authority/control-transfer.md`).
- **Commands** use the normal lifecycle (`../../../computer/commands/lifecycle.md`)—no alternate “physics bypass.”

---

## Flight intent layers (stack from detail to strategic)

Higher layers **compose** lower ones; disabling a higher layer drops to manual or hold only if policy allows.

| Layer | Typical operator | Outputs | Shuttle example (your sim) |
| --- | --- | --- | --- |
| **L0 — Manual piloting** | Pilot at stick / thruster pack | instantaneous **moment / thrust requests** capped by flight rules | Works today: joystick → RCS / impulse trims |
| **L1 — Attitude / velocity hold** | Pilot or autopilot “hold” modes | PID-style **setpoints** relative to frame | “keep nose on bay marker” |
| **L2 — Guided path / waypoints** | Helm, autopilot | **time-parameterized curve** or discrete waypoints + speed profile | Approach to station along a lane |
| **L3 — Voyage plan** | Command / Navigator | **multi-leg itinerary** (insystem hops, warp legs, delays, exclusions) | “Earth → Starbase charted route” |

**Rule:** plotting a course is always **elevating** to **L2+** unless you explicitly stay in pure L0. The computer should surface that in UI so players understand why docking assist is inactive in raw manual.

---

## Who may command what

- **Captain / helm** — primary **L2/L3** on the commanded vessel unless posture or casualty reassigns.
- **Chief flight control / ops** — may load **alternate plans**, constrain envelopes under damage.
- **Starbase / port traffic (“ATC”)** — does **not** fly your ship remotely by default; it publishes **authority-bound constraint volumes** and **slots** your ship **accepts or negotiates**.
- **Aux craft** inherit the same stack; parental ship may impose **fleet policy caps** when embarked or tethered.

**Control-transfer** semantics apply whenever “who is flying” moves between consoles or between **mothership flight ops** and **shuttle** links.

---

## Safe areas: constraint volumes

To land in a bay or dock at a starbase, simulations need geometry that is boring for computers and legible for players: **flight constraint volumes**.

### Volume kinds (catalog)

Each volume is authored by **facility** or **ship class** profiles and keyed by **`volume_id`**:

| Kind | Meaning |
| --- | --- |
| `STARBASE_APPROACH_CORRIDOR` | Ingress lane from holding to inner traffic; speed & lateral limits |
| `BAY_CAPTURE_ENVELOPE` | Region where **guided capture** is allowed (tractor / field assist optional) |
| `LANDING_PAD` | Final touchdown volume with glide slope and yaw alignment specs |
| `MAG_LOCK_BOX` | Small volume for final alignment before mechanical capture |
| `EXCLUSION` | Forbidden (sensor scatter, reactor plume cone, firing arcs) |

### Fields (minimum schema)

```text
volume_id, parent_frame_id, hull_or_station_pose,
geometry_kind (Capsule/OBB/PolyTube),
lane_width, glide_slope_deg, speed_cap_ms, accel_cap_ms2,
alignment_tolerance_deg,
clearance_state (CLEAR, CAUTION, NO_GO — from traffic + sensors),
owner_authority id (whose policy — ship, station, planetary)
```

**Clearance gradients:** inside a corridor you can show **GREEN / AMBER / RED** tiers by distance-to-centerline and closure rate—borrowed from aerospace **PWS** intuition without implementing full FAA rules.

---

## Guided bay entry (shuttle → ship or station)

### Phases

1. **Acquisition** — shuttle enters **`BAY_CAPTURE_ENVELOPE`** with **traffic slot** acknowledgment (authenticated message from mothership ATC service or bay controller).
2. **Velocity matching** — autopilot (**L2**) drives relative velocity toward **cone** thresholds; pilot may supervise or hand-fly (**L0**) if within volume and within caps.
3. **Alignment / capture** — **MAG_LOCK_BOX** narrows tolerated errors; mechanical / field clamp engages.
4. **Secure** — interlocks: launch doors close, tractors release, **`DOCK_SECURE`** asserted to EPS and transit systems.

Failures: **abort** transitions to station-keeping hover outside capture or vectored overshoot wedge—deterministic playbook per class.

**Tractors** optional: modeled as bounded force assist that **never** overrides propulsion harder than **`TRACTOR_AUTHORIZED_CAP`** in policy.

---

## Starbase traffic and large ship maneuvering

Same **volume catalog** scaled up:

- **Traffic lanes** for **capital ships** exiting spacedocks: phased **movement authority** (“you are cleared to **inner marker**”).
- **Tug assist** modeled as externally applied **Δv budget** hooks (facility resource) consumed per slot.
- **Magnetic keel / docking port alignment** analogous to shuttle **MAG_LOCK** but heavier tolerances.

**Starbase ATC** submits **constraints** to your ship computer; your **verifier** must reject internal commands that violate **active facility agreements** unless **emergency declare** posture (logged, audited).

---

## Interstellar and inter-system plotting (L3)

High-level voyages use a **sparse graph**:

- **Nodes**: star systems, major stations, known hazards (“exclusion overlays”).
- **Edges**: weighted by **warp leg class** + **estimated fuel/time** + **political corridors** when relevant.
- **Leg types**: **`INSYSTEM_IMPULSE`** (propulsion envelopes), **`WARP_TRANSITION`** (coil/deflector/power checks), **`PORT_CALL`** (ATC handshake required before final approach legs).

Detailed **warp factor selection** feeds existing reactor/deflector verifier (`power-and-propulsion-basics.md` commanded warp sequence).

**Star charts** remain **presentation**—underneath we only need IDs, edges, and **posture overlays** affecting allowed routes.

---

## Verifier and sensor coupling (minimal until Q-043/Q-044)

Before **propulsion planning** admits a commanded change:

1. Evaluate **effective constraint volumes** in the active reference frame (+ predicted horizon **`T_horizon`**).
2. Fuse **traffic clearance**, **hazard warnings**, **degraded-mode caps** (`M*`).
3. If violation predicted → **rewrite** intent to safe hold or propose alternate slot.

Better **sensor truth** replaces synthetic volumes over time—it is the **same interface**, higher confidence weights. Baseline plumbing: `../sensors/sensor-data-architecture-pipeline-and-truth-layers.md` (still **Q-043 / Q-044** for modality matrices and evidence detail).

---

## Manual-only craft (your Oberth shuttle case)

Pure **L0** is legitimate for training or battle damage. Plotting assistance requires:

- **Nav computer** minimally healthy and **constraints loaded** OR
- **Pilot accepts NO_ASSIST covenant** — higher crash liability, still cannot exceed hull **stress envelope** unless override class.

Teaching flow: unlock **L1** attitude hold → **L2** corridor docking practice → **L3** for return-to-mother-ship itineraries.

---

## Computer integration (contracts)

**Publish**

- active layer (`L0`–`L3`), active `volume_ids`, clearance tier, ATC slot status, voyage leg index

**Accept**

- plan load (L3), waypoint upload (L2), assist mode selects, bay slot requests, emergency corridor breakaway

**Audit**

- trajectory replan events, ATC constraint changes, voluntary NO_ASSIST windows

---

## Related docs

- `../propulsion/impulse-fusion-electric-and-plasma-routing.md`
- `../propulsion/warp-geometry-and-coils.md`
- `../../../computer/authority/control-transfer.md`
- `../../../computer/operations/m3-survival-matrix.md` (flight row)
- Future: sensors Q-043/Q-044 enrich constraint confidence
