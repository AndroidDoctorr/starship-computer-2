# Mode Transition Triggers (v0)

## Short answer

Yes, transitions are unique to each subsystem, but they should be evaluated through one shared ship-level arbiter.

Use a two-layer model:

1. **local subsystem trigger logic** (power, propulsion, compute, network, life support)
2. **global mode arbiter** that converts local states into ship mode `M0` to `M4`

## Trigger architecture

Each subsystem publishes a health vector at fixed intervals:

- severity level (`0` to `4`)
- confidence value (`0.0` to `1.0`)
- trend (`improving`, `stable`, `degrading`)
- primary cause code
- recommended local constraints

The ship-level arbiter consumes all vectors and determines current operating mode.

## Subsystem-local trigger bands (starter defaults)

These are initial defaults for simulation and can be tightened per ship class.

### 1) Power and EPS

- `M1` candidate: reserve margin < `25%` for > `30s`
- `M2` candidate: reserve margin < `15%` for > `15s` or automatic shedding active
- `M3` candidate: reserve margin < `8%` for > `10s` or repeated EPS segment trips
- `M4` candidate: grid islanding with cross-zone sync unavailable

### 2) Reactor and thermal

- `M1` candidate: thermal margin < `20%`
- `M2` candidate: thermal margin < `12%` or containment stability warnings
- `M3` candidate: thermal margin < `6%` or protective down-mode engaged
- `M4` candidate: control authority split across isolated reactor islands

### 3) Compute cores and control coherence

- `M1` candidate: non-critical workload starvation or rising scheduling jitter
- `M2` candidate: Class B service degradation or sustained core divergence warnings
- `M3` candidate: command-primary failover in progress with constrained authority
- `M4` candidate: loss of coherent central authority across control zones

### 4) Network and timing coherence

- `M1` candidate: increased latency/jitter above advisory limits
- `M2` candidate: deterministic-control QoS misses beyond threshold
- `M3` candidate: intermittent partition affecting critical command paths
- `M4` candidate: sustained partition with independent control islands

### 5) Life support integrity

- `M1` candidate: localized habitat drift requiring correction
- `M2` candidate: multiple zones outside nominal bands
- `M3` candidate: life-support reserve protections active
- `M4` candidate: life-support islands unable to share balancing capacity

See `../../systems/groups/life-support/life-support-architecture-procedures-and-supervision.md` for zoning (`PZ`/`HI`), containment ladder, and procedural IDs.

## Arbiter decision policy

### Severity fusion

At each cycle:

1. collect each subsystem’s confirmed severity and confidence
2. apply **class-specific subsystem weights** so domains that matter more to a hull’s safety case swing the fused score faster (see below)
3. apply persistence windows to avoid mode flapping
4. decide mode transition (up, hold, or down)

#### Weighted fusion (v0 default)

Each subsystem publishes integer severity `s_i ∈ {0,…,4}` with confidence `c_i`.  

Compute a **weighted score** per domain: `score_i = s_i × w_i × c_i` (treat confidence as a multiplier, not a second guess).

Let `S_max = max_i(score_i)`.  

Let `S_2plus` be the count of domains with `score_i ≥ 2.0` after weighting (tune the `2.0` cutoff in ship policy if needed).

**Escalation hints (non-exhaustive, arbiter may combine with bands above):**

- if any domain’s **unweighted** severity is `4` with `c_i ≥ 0.9`, bias hard toward `M4` evaluation
- if `S_max` clears the next mode’s entry threshold for sustained persistence, escalate
- if `S_2plus ≥ 2` and both trending **degrading**, bias toward `M2` or higher even if no single `s_i` is yet at local `M3` band

Weights `w_i` are **ship-class defaults** below; mission packet may apply bounded deltas (for example +0.05 to reactor weight during high patrol tempo) without exceeding `[0.85, 1.30]` per domain unless a new policy revision ships.

#### Subsystem weights by ship class

**Medium** is the normalized `1.00` row. Small ships overweight fragile singletons; large ships overweight partition-style failures and underweight single-zone life-support blips when redundancy is healthy.

| Domain | Small | Medium | Large |
| --- | ---: | ---: | ---: |
| Power and EPS | 1.18 | 1.00 | 1.06 |
| Reactor and thermal / containment | 1.15 | 1.00 | 1.10 |
| Compute cores and control coherence | 1.22 | 1.00 | 1.04 |
| Network and timing | 1.14 | 1.00 | 1.08 |
| Life support | 1.12 | 1.00 | 0.94 |
| Propulsion (health vector if split out) | 1.05 | 1.00 | 1.02 |

**Life-support note on large hulls:** the lower weight assumes **verified multi-zone capacity** in telemetry. If redundancy drops below policy proof thresholds, automatically clamp that weight back toward `1.00` or higher for the remaining cruise.

### Transition rules

- **Escalation**: fast path (seconds) when severity increases in critical domains
- **De-escalation**: slow path (minutes) requiring sustained stability and trend improvement
- **Hysteresis**: each mode has separate enter/exit thresholds

### Example policy behavior

- one subsystem at severe (`3`) with high confidence can force `M3`
- two or more subsystems at moderate (`2`) with degrading trend can force `M2`
- `M4` requires partition/isolation criteria, not just high load

## Command gating by mode transition

When mode changes, command policy updates immediately:

- recompute allowed command sets
- cancel or queue newly disallowed command intents
- preserve already executing safety-critical actions unless unsafe

## Why this model works

- preserves system-specific realism
- keeps one clear ship state for operators and gameplay logic
- avoids brittle single-metric triggers
- supports class-specific tuning without changing architecture

## Tuning knobs for ship classes

- threshold percentages
- persistence windows
- subsystem weights
- escalation/de-escalation speed
- survival-mode allowed command subsets
