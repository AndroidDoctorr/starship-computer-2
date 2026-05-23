# Computer Network Topology (v0)

## Purpose

Define the shipboard data network topology and re-routing behavior that carries command, telemetry, control, and discretionary traffic between consoles, devices, subsystems, and the redundant computer cores.

This page intentionally mirrors the EPS topology described in `../systems/power-and-propulsion-basics.md`. The engineering reasoning is the same on both sides:

- no single conduit failure should black out a critical zone
- damaged segments must be isolated quickly
- the surviving graph must keep safety-critical traffic moving
- re-routing must be automated, bounded, and auditable

The medium is different (photons in fiber instead of warp plasma in conduit) but the graph shape and the supervisor responsibilities map closely.

For the logical service model the network connects, see `architecture.md`. For redundant compute layout it serves, see `redundancy-and-failover.md`.

## Topology layers

The shipboard network is a **multi-tier sectional radial-ring hybrid** with a dedicated overlay for safety-critical control traffic and an out-of-band emergency channel.

### Tier 0: dedicated control fabric

A separate, deterministic real-time fabric is reserved for Class A safety-critical traffic (reactor, propulsion stabilization, containment, flight-safety loops).

- physically separated cabling from the general backbone where possible
- time-sensitive networking discipline with reserved time slots per Class A flow
- pre-computed contingency routes loaded at every switching node so reconvergence does not require live shortest-path computation
- this fabric is the data-side analogue of the dedicated direct-plasma trunks for warp/deflector

### Tier 1: optical data network (ODN) backbone

A pair of counter-rotating optical rings runs around each major hull volume.

- two separate fiber paths around each hull, signals travelling opposite directions
- a single ring break leaves every backbone node still reachable via the surviving direction
- backbone nodes sit at section boundaries, computer core complexes, and major payload areas
- inter-hull cross-tie fibers connect saucer, engineering, and nacelle backbones at multiple physically separated points

This makes the backbone effectively a partial mesh at the hull scale rather than a pure ring or pure tree.

### Tier 2: section fabric

Within each hull section, a switched fabric (Clos-style fat-tree) connects local nodes.

- every section node has at least two uplinks into the backbone, landing on different backbone nodes
- east-west traffic inside a section stays inside the section fabric and does not consume backbone bandwidth
- sectional fabrics are joined to neighboring sections by **cross-tie links** that stay normally idle and are activated by the network supervisor when re-routing is needed

### Tier 3: endpoint dual-homing

Devices, consoles, and subsystem controllers are dual-homed into the section fabric.

- each endpoint has two independent links into different section switches
- safety-critical endpoints (reactor controllers, life-support nodes, bridge consoles) get the two links on physically separated cable runs
- discretionary endpoints (recreational devices, holodeck-class loads) may share runs to reduce cable mass

### Out-of-band emergency channel

A low-bandwidth, high-resilience channel survives major ODN damage.

- runs over auxiliary cabling and short-range RF where line-of-sight allows
- carries command-continuity heartbeats, mode-transition broadcasts, and minimal text/voice between the bridge, engineering, and surviving cores
- not capable of full telemetry or control traffic, but enough to keep the chain of command intact during severe damage

This is the data-side analogue of the EPS return/dump network: a deliberately simpler parallel path that exists for survivability, not throughput.

## Why this topology

- pure tree topology is cheap but a single backbone failure blacks out an entire branch
- pure mesh maximizes paths but explodes switching complexity and policy surface
- multi-tier sectional radial-ring hybrid keeps switching complexity bounded while guaranteeing every endpoint has at least two paths to a healthy core
- separating the Class A control fabric prevents bulk traffic spikes (sensor dumps, holodeck workloads, large data transfers) from displacing safety-critical scheduling

## Re-routing behavior

Re-routing is automated, hierarchical, and bounded. Network supervisor runs on the redundant computer cores under Class A scheduling, alongside (and sharing patterns with) the EPS supervisor.

### Continuous (nominal) behavior

- every switching node publishes link health, latency, jitter, and queue depth at fast cadence
- supervisor maintains preferred path assignments per traffic class
- pre-computed contingency routes are kept warm at every node, indexed by failed-link identity

### On link fault (millisecond-scale containment)

1. local switching nodes detect link loss or quality collapse
2. Class A flows immediately fail over to their pre-computed contingency path on the same fabric
3. Class B/C/D flows reconverge using link-state updates (slower, but tolerable for these classes)
4. supervisor receives reduced-graph state and confirms the new path assignments meet QoS targets

### On backbone segment loss (seconds-scale redistribution)

1. counter-rotating ring direction absorbs the loss for backbone-only flows
2. inter-hull cross-tie fibers carry traffic that previously crossed the broken segment
3. supervisor reschedules deterministic time slots on surviving Tier 0 paths
4. discretionary (Class D) traffic is rate-limited or paused to preserve bandwidth for higher classes

### On graph degradation beyond redundancy budget

1. supervisor declares network-local severity escalation to the ship-level mode arbiter (see `operations/mode-transitions.md`)
2. command admission tightens by class according to the policy in `operations/degraded-modes.md`
3. orchestration layer falls back to partition-aware behavior described in `commands/multi-endpoint-orchestration.md`
4. if partition becomes sustained, ship transitions toward `M4` and isolated zones run constrained local control envelopes

### Operator-facing behavior

- bridge and engineering see a live network graph view with link health, isolated segments, and class-by-class headroom
- automatic re-routing is announced as a posture event with cause code, not as silent reconfiguration
- manual route overrides are possible but require elevated authority and pass through the same supervisor safety checks (see `authority/overrides-and-lockouts.md`)

## Comparison to EPS

The shipboard data network and the EPS plasma network share the same engineering shape because they solve the same problem against different physics.

| Concern | EPS (plasma) | Computer network (data) |
| --- | --- | --- |
| High-priority dedicated path | dedicated direct-plasma trunks for warp/deflector/transporter | Tier 0 control fabric for Class A flows |
| Backbone | radial primary spokes from core to each hull volume | counter-rotating ODN rings around each hull with inter-hull cross-ties |
| Sectional redundancy | sectional rings (loop feeds) | switched section fabrics with dual uplinks |
| Cross-section bypass | cross-tie conduits with isolation valves | sectional cross-tie links activated by supervisor |
| Endpoint connection | branch feeds (single path, sectional ring above provides redundancy) | dual-homed endpoints into separate section switches |
| Survivability fallback | return/dump network | out-of-band emergency channel |
| Fault containment timescale | millisecond-scale isolation valves | millisecond-scale Class A failover, seconds-scale Class B-D reconvergence |
| Supervisor authority | EPS supervisor on Class A scheduling | network supervisor on Class A scheduling |
| Degradation escalation | feeds severity into ship-level mode arbiter | feeds severity into ship-level mode arbiter |

Practical consequence: an operator who understands EPS re-routing already understands the data network re-routing model, and the audit/operator surfaces present them in the same language.

## Integration references

- `architecture.md` - logical service model and compute substrate the network connects
- `redundancy-and-failover.md` - dual-core execution and time/state coherence that depend on Class A fabric guarantees
- `commands/addressing.md` - hierarchical addressing model that resolves to endpoints over this topology
- `commands/multi-endpoint-orchestration.md` - partition-aware orchestration when network reachability is degraded
- `operations/degraded-modes.md` - ship-mode behavior on partition or sustained network impairment
- `operations/mode-transitions.md` - subsystem trigger bands for network and timing coherence
- `authority/overrides-and-lockouts.md` - lockout behavior during network partition
- `../systems/power-and-propulsion-basics.md` - parallel EPS topology and re-routing model

## Open implementation notes

- exact ring count per hull volume should be tunable per ship class
- backbone fiber path separation policy (minimum physical separation between paired runs) should be specified per hull design
- contingency-route table size and refresh cadence should be tuned against switching-node memory budget
