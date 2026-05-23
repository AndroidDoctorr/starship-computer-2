# Degraded Operations and Failover (v0)

## Purpose

Define predictable behavior when ship systems partially fail, especially:

- power shortfall events
- loss of primary computer authority
- network segmentation between control zones

The core rule is graceful degradation, not chaotic collapse.

## Operating mode ladder

The computer should always be in one explicit mode.

1. **M0 Nominal**
   - all major services available
   - full mission profile allowed

2. **M1 Constrained**
   - mild resource pressure or localized faults
   - non-critical workloads are throttled

3. **M2 Degraded**
   - significant power, compute, or network impairment
   - mission capability is reduced to critical and near-critical domains

4. **M3 Survival**
   - severe impairment
   - only life safety, containment, minimum propulsion control, and command continuity remain

5. **M4 Isolation/Emergency Recovery**
   - segmented or partially disconnected control domains
   - each island runs conservative local safety loops while coordination is restored

For transition trigger logic and starter numeric bands, see `mode-transitions.md`.

## Degrade triggers (examples)

- sustained power reserve below configured margin
- reactor or EPS instability beyond threshold
- active core divergence or watchdog failures
- critical network partition or timing coherence failure
- thermal margin collapse in propulsion or deflector control

## Class-based shedding policy

Use compute/workload classes from `../architecture.md`:

- Class D (discretionary) sheds first
- Class C (advisory/AI) sheds second
- Class B (mission-critical) is reduced only when necessary
- Class A (safety-critical control loops) is preserved as long as physically possible

This applies to both compute scheduling and power allocation.

## Scenario A: sudden low-power event

### Detection

- reserve margin drops quickly
- EPS pressure and flow protections trigger
- power forecast indicates deficit window

### Automatic response order

1. freeze new discretionary admissions
2. cap non-essential subsystem output
3. trigger load-shedding profile by area and class
4. switch eligible loads to backup fusion buses
5. re-evaluate propulsion envelope and restrict aggressive warp profiles
6. maintain life support, containment, and core command paths

### Operator-facing behavior

- bridge and engineering receive explicit "power posture" status
- command system rejects disallowed requests with remediation hints
- suggested actions are prioritized (for example reduce deflector draw, down-mode mission payload)

## Scenario B: loss of main command-primary core

This extends the ladder defined in `../redundancy-and-failover.md`.

### Automatic response order

1. suspend non-critical command admissions for transfer window
2. promote validated standby core (A<->B fast path, tertiary if required)
3. restore safety-critical dispatch first
4. replay or reconcile unacknowledged intents by idempotency policy
5. re-open mission-critical command admissions
6. re-open advisory/discretionary domains last

### Continuity guarantees

- no unsafe actuator discontinuity
- deterministic audit continuity with transfer marker
- explicit operator event for cause, affected domains, and current mode

## Scenario C: control-network partition

When ship network segments cannot maintain full coherence:

- central authority remains policy source of truth where reachable
- isolated zones run constrained local control envelopes only
- privileged actions requiring global validation are denied or queued
- once connectivity returns, perform state reconciliation before full authority restoration

## Command behavior in degraded modes

Each command should be evaluated against:

- effective criticality class (`C0` to `C3`)
- current operating mode (`M0` to `M4`)
- local domain health and trust status

Default decision pattern:

- `C0` and discretionary commands: reject early in `M2+`
- `C1` routine commands: allow only if local domain budget exists
- `C2` high-risk commands: require stronger assurance and tighter bounds
- `C3` critical commands: allowed only through constrained policy paths

For explicit M3 per-subsystem allow/deny behavior, see `m3-survival-matrix.md`.

## Manual override in degraded operation

Admin override still works, but with stricter checks:

- stronger assurance tier requirement
- narrower scope defaults
- shorter expiry
- enhanced logging

Break-glass paths may exist, but must remain explicitly bounded and review-flagged.

## Recovery sequencing

Recovery should be staged, not all-at-once:

1. stabilize safety loops and thermal margins
2. re-establish time/state coherence across active cores
3. restore network trust and reconcile divergent state
4. re-enable mission-critical domains
5. re-enable advisory/discretionary domains

## Automation baseline

Automation is primary in failure handling.

- the system should execute initial containment and shedding automatically
- humans approve strategic tradeoffs and exceptional risks
- if a human must micromanage first-response under routine faults, the model is under-automated

## Simulation hooks

For each mode transition, emit:

- trigger cause code
- affected domains
- shed-load summary
- command-denial summary by class
- recovery ETA estimate and confidence
