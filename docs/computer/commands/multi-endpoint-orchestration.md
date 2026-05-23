# Multi-Endpoint Command Orchestration (v0)

## Purpose

Define how one approved command is executed across many endpoints with deterministic outcomes.

Examples:

- red alert fan-out (alerts, lighting, door posture, UI posture)
- ship-wide lockout changes
- area-wide environmental configuration shifts

## Core rule

Use **staged commit with compensating actions**, not naive fire-and-forget.

Reason:

- all-or-nothing is often unrealistic across distributed hardware
- partial success is inevitable under fault, lag, or partition
- operators still need one authoritative command outcome

## Execution model

### Stage 0: orchestration plan build

Before dispatch:

- expand target expression into concrete endpoint set
- group endpoints by domain and safety dependency
- attach idempotency keys for every endpoint intent
- attach rollback or compensation recipe per domain where safe

### Stage 1: preflight readiness

Validate:

- endpoint reachability and trust state
- local safety preconditions
- available resource budget for fan-out workload
- policy eligibility at current `(AlertPosture, DegradedMode)`

If minimum required cohort is not ready, fail before actuation and return remediation.

### Stage 2: commit waves

Dispatch in deterministic waves:

1. **wave A: safety and command continuity endpoints**
2. **wave B: posture-signaling and control-surface endpoints**
3. **wave C: discretionary or cosmetic endpoints**

Progress to next wave only after success threshold for current wave is met.

### Stage 3: reconcile and close

When waves finish or timeout:

- compute final authoritative outcome
- trigger compensation for failed mandatory intents where defined
- emit final outcome plus unresolved endpoint list

## Outcome contract

Every multi-endpoint command must end in one of:

1. **Succeeded**
   - mandatory cohorts met
   - optional misses, if any, are within policy tolerance

2. **SucceededWithDegradation**
   - command objective achieved
   - one or more optional cohorts failed or timed out

3. **PartiallyAppliedUnsafe**
   - mandatory cohort miss without safe compensation completion
   - requires immediate operator visibility and follow-up workflow

4. **FailedBeforeActuation**
   - preflight threshold not met
   - no endpoint changed state

5. **FailedCompensated**
   - partial actuation occurred
   - compensation restored safe baseline or approved fallback

## Threshold policy

Each action catalog entry must define:

- mandatory cohorts
- optional cohorts
- minimum success ratio per cohort
- maximum per-wave timeout
- compensation requirement by failure type

Red alert starter baseline:

- mandatory: command continuity + threat signaling
- optional: cosmetic ambient effects
- never report full success if mandatory cohorts are below threshold

## Compensation model

Compensation is action-specific and policy constrained.

Patterns:

- **revert compensation**: restore prior state where safe and fast
- **forward compensation**: apply alternate safe state when true revert is risky
- **operator-assisted compensation**: queue required human actions with strict priority

Never compensate by violating higher-priority safety or containment constraints.

## Idempotency and replay

For each endpoint intent:

- include deterministic intent id
- endpoint must treat repeated deliveries of same intent id as no-op equivalent after first success
- retries use bounded backoff and stop at policy retry limit

On failover:

- new command-primary replays unacknowledged intents using same ids
- reconciliation must avoid double-apply side effects

## Preemption and concurrency

- higher-criticality orchestration can preempt lower-criticality fan-outs at wave boundaries
- if preempted command is resumable, keep orchestration state checkpointed
- if not resumable, execute compensation and close with explicit preemption reason

## Partition behavior

When network partitions exist:

- execute only within coherent reachable zones
- mark unreachable cohorts as pending with conservative safety floor
- deny completion claims that require unreachable mandatory cohorts
- auto-reconcile deferred cohorts when partition heals, if still policy-valid

## Operator feedback and LCARS behavior

Expose multi-endpoint execution as first-class status, not hidden logs:

- active wave, cohort success ratio, timeout countdown
- endpoint failures grouped by cause class
- explicit distinction between degraded success and unsafe partial application
- one tap or voice shortcut to open remediation workflow

## Audit requirements

Log at minimum:

- orchestration id and parent command id
- resolved endpoint set and cohort mapping
- per-wave dispatch and ack timeline
- retries, timeouts, and compensation actions
- final outcome class and rationale
- unresolved endpoint list at close

## Integration references

- `lifecycle.md`
- `../architecture.md`
- `../operations/alert-posture.md`
- `../operations/degraded-modes.md`
