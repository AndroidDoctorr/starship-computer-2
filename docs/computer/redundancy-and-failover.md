# Core Redundancy and Failover (v0)

## Purpose

Define how the computer's core complexes are arranged for redundancy, how state is kept coherent across them, and how authority transfers without unsafe discontinuity.

This page covers hardware-architecture concerns. For the logical service model and compute substrate, see `architecture.md`. For ship-mode behavior during partial failure, see `operations/degraded-modes.md`.

## Redundant core architecture for real-time control

For safety-critical domains (especially reactor control), treat the computer as an active-redundant control pair:

- **Core A** and **Core B** both run the same deterministic control code and models
- one core is **command-primary** for outbound actuator authority at a time
- the other core is **hot-standby validator**, continuously computing the same next control decisions

The standby is not idle.  
It stays state-current so authority can transfer without re-initializing control loops.

## Time and state coherence model

Precision control requires consistent time and state across both cores.

Use:

- shared high-stability ship timebase
- bounded inter-core clock skew policy
- deterministic command ordering and state-transition logs
- monotonic sequence numbers on control frames and telemetry frames

If skew or ordering guarantees are violated, system must down-scope to conservative mode until coherence is restored.

## Dual-core execution pattern (safety-critical path)

For each control cycle:

1. both cores ingest the same telemetry frame set (with sequence id)
2. both compute candidate actuator outputs
3. standby compares primary output against local expected envelope
4. if outputs are coherent, primary dispatches command frame
5. both cores append identical audit/state transition records

This gives fast divergence detection without inserting large latency.

## Failover behavior (graceful transfer)

Failover should preserve control continuity, not restart control logic from cold state.

Failover triggers can include:

- primary core fault or watchdog failure
- sustained output divergence beyond policy threshold
- timing-coherence failure
- commanded maintenance switchover

Failover sequence:

1. freeze new non-critical command admission for a short transfer window
2. promote standby to command-primary using last committed sequence id
3. replay unacknowledged outbound control intents if required by idempotency policy
4. resume critical control dispatch first, then normal command admission
5. emit high-visibility audit and operator event with transfer cause

Design goal is bounded transfer time with no unsafe actuator discontinuity.

## Planned switchover and keeping both cores current

For scheduled maintenance, use make-before-break behavior:

- run continuous state replication and checkpoint verification
- perform health gate before role swap (compute, storage, I/O, timing coherence)
- execute controlled role swap during stable operating envelope when possible
- keep off-duty core updated as hot standby after maintenance return

Never leave one core stale for long intervals in high-energy operations.

## Galaxy-class core layout mapping (canon-aligned v0)

For Galaxy-class style configuration, map redundancy as:

- two primary-hull cores operating in parallel clock-sync for zero-interrupt primary failover
- one engineering-hull core (near deflector/battle section region) as tertiary backup and separated-flight support

Reference alignment (TNG technical-manual lineage):

- three redundant cores total
- either primary core can instantly assume full primary load if its peer fails
- engineering-hull core backs up saucer cores and supports battle-section operations

## Tertiary core role and performance posture

Engineering-hull core should not be treated as "weaker hardware" by default.

Instead, model it as:

- fully capable of ship-primary computing load in emergency
- normally running in synchronized warm-standby or constrained active-support mode
- carrying local engineering/battle-section responsibilities that can increase failover transition work

Operationally this can feel slower during promotion, not because raw compute is lower, but because:

- authority transfer scope is larger
- some non-critical domains are intentionally deferred during recovery
- network and session re-binding work is prioritized for critical control paths first

## Three-core failover ladder

Use a deterministic failover ladder:

1. **primary pair failover (A <-> B)**
   - near-instant transfer for safety-critical control domains

2. **tertiary promotion (Engineering core)**
   - bounded but longer transfer window than A<->B
   - critical control loops and safety domains promoted first
   - non-critical functions may remain degraded until full reconciliation completes

3. **stabilize and rehydrate**
   - rebuild redundant pair as soon as practical
   - return to dual-primary operation for high-energy mission phases

## Integration references

- `architecture.md` for compute substrate and logical service model
- `operations/degraded-modes.md` for ship-mode behavior during core loss
- `operations/mode-transitions.md` for trigger logic that includes failover events
