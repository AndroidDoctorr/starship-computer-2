# Command Preemption Policy (v0)

## Purpose

Define deterministic behavior when a higher-priority command arrives while lower-priority work is in flight.

This policy applies across single-endpoint and multi-endpoint commands.

## Core principle

Preemption is **criticality-driven and safety-constrained**:

- higher criticality can interrupt lower criticality
- no preemption step may violate active safety envelopes
- command outcomes must remain unambiguous to operators

## Command execution states

Standard in-flight states:

1. `Queued`
2. `Dispatching`
3. `Executing`
4. `AwaitingAck`
5. `Completed`
6. `Failed`
7. `Compensating`
8. `Preempted`
9. `ResumablePaused`
10. `Canceled`

## Preemption decision inputs

At preemption decision time, evaluate:

- effective criticality class of incoming and in-flight command (`C0` to `C3`)
- current alert posture and degraded mode
- subsystem safety constraints and rollback feasibility
- command idempotency class and compensation capability
- command phase (queued vs executing vs compensation)

## Default preemption matrix (v0)

### Incoming `C3`

- preempt `C0` and `C1` immediately
- preempt `C2` at safe boundary unless explicit policy marks in-flight `C2` as non-interruptible
- never preempt active safety loop controls required to keep system stable

### Incoming `C2`

- preempt `C0` immediately
- preempt `C1` at safe boundary
- do not preempt other `C2` or `C3` by default unless policy declares explicit superiority path

### Incoming `C1`

- does not preempt `C2` or `C3`
- may reorder with `C0` in queue

### Incoming `C0`

- no preemption authority

## Safe boundary rules

A preemption boundary is valid only if all are true:

- actuator transition can pause without unsafe transient
- partial side effects are either idempotent or compensable
- endpoint confirms pause or handoff marker
- audit log captures exact boundary sequence id

If no safe boundary is found within timeout, keep in-flight command and queue incoming command with explicit reason.

## Action on preemption

When a command is preempted:

1. mark command `Preempted` with reason code
2. classify as `ResumablePaused` or `Canceled`
3. if canceling after side effects, run compensation workflow
4. dispatch higher-priority command
5. after completion, evaluate resume eligibility for paused command

## Resume policy

Resume only if:

- original policy checks still pass in current context
- target state assumptions remain valid
- no superseding command invalidated original intent
- resume window has not expired

Otherwise close as `Canceled` with remediation guidance.

## Non-preemptible classes

By default, mark these as non-preemptible while actively executing:

- reactor or containment stabilization micro-sequences
- life-support survivability floor enforcement actions
- command-audit integrity preservation actions

These may still be superseded by tighter safety logic inside the same control domain.

## Multi-endpoint orchestration interaction

For wave-based orchestration:

- preemption may occur at wave boundaries by default
- intra-wave preemption allowed only where per-endpoint safety boundary exists
- mandatory cohort failure caused by preemption requires compensation or explicit unsafe-partial outcome

See `multi-endpoint-orchestration.md`.

## Alert posture and degraded mode interaction

- in `Red` posture, preemption aggressiveness increases for `C3` arrivals
- in `M3` and `M4`, pause and compensation thresholds become stricter due to reduced margins
- commands that are disallowed after mode/posture change should be canceled or paused per policy, never silently dropped

## Operator feedback contract

On every preemption event, surface:

- preempting command id and class
- affected command ids
- action taken (`Paused`, `Canceled`, `Compensating`)
- whether auto-resume is eligible
- required operator action, if any

## Audit requirements

Log at minimum:

- preemption decision inputs and policy rule id
- boundary sequence marker and endpoint acknowledgments
- compensation and resume decisions
- final disposition of both preempting and preempted commands

## Integration references

- `lifecycle.md`
- `../operations/degraded-modes.md`
- `../operations/alert-posture.md`
- `multi-endpoint-orchestration.md`
