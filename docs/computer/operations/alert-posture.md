# Alert Posture and Transitions (v0)

## Purpose

Define deterministic behavior for **Normal**, **Yellow Alert**, and **Red Alert**:

- transition triggers and hysteresis
- posture-specific command, auth, and UI deltas
- authority and co-approval rules for declare and clear actions

This spec complements degraded operation mode (`M0` to `M4`) and does not replace it.

## Core model

Alert posture and degraded mode are separate state axes:

- **Alert posture** answers: "How immediate is the threat?"
- **Degraded mode** answers: "How impaired is the ship?"

Operational state is the pair:

- `(AlertPosture, DegradedMode)` such as `(Red, M2)`

Policy evaluates both axes for every command.

## Alert posture states

1. **Normal**
   - baseline mission posture
   - standard workflow pacing and operator load

2. **Yellow Alert**
   - elevated risk and readiness posture
   - increased sensor and defensive readiness
   - tighter validation and faster escalation paths

3. **Red Alert**
   - active or imminent severe threat
   - maximum defensive and command readiness
   - strongest operational gating and highest feedback urgency

## Transition triggers (starter policy)

### Normal -> Yellow

Any of:

- validated threat indicator above advisory threshold
- command declaration by authorized role with rationale
- correlated subsystem anomalies suggesting probable hostile or hazard event

### Yellow -> Red

Any of:

- direct hostile engagement or confirmed attack
- imminent collision or containment-threatening event
- command declaration by authorized role with rationale

### Red -> Yellow

All of:

- no active severe-threat indicators
- stabilization window satisfied
- authorized de-escalation approval complete

### Yellow -> Normal

All of:

- sustained low-risk telemetry over policy window
- no unresolved high-priority incident flags
- authorized de-escalation approval complete

## Hysteresis and anti-flap policy

To prevent posture oscillation:

- **escalation** is fast path (seconds)
- **de-escalation** is slow path (minutes)
- each posture has separate enter and exit thresholds
- downshift requires sustained stability window plus confidence floor
- repeated posture toggles in short interval trigger temporary hold and supervisor review prompt

Starter windows:

- `Red -> Yellow`: minimum hold `120s` after last severe trigger clear
- `Yellow -> Normal`: minimum hold `300s` after elevated triggers clear

## Command and auth deltas by posture

These are policy overlays on top of base command criticality and degraded mode rules.

### Normal posture overlay

- baseline class-to-control mapping from `../authority/authorization.md`
- no global tightening beyond normal policy

### Yellow posture overlay

- increase assurance requirement by one tier for commands that are `C2` or can widen blast radius
- require explicit operator confirmation for selected `C1` actions that affect multi-zone scope
- shorten override expiry defaults
- increase audit verbosity for security, propulsion, and lockout domains

### Red posture overlay

- require strongest available assurance for all `C2` and `C3`
- disable non-essential mission payload command admissions by default
- require dual authorization for high-impact de-escalatory and broad-scope authority changes
- increase deny-first behavior for ambiguous intent even on previously tolerated low-impact shortcuts
- force high-priority event feedback in all active command-capable interfaces

## LCARS and interface behavior by posture

### Yellow posture UI behavior

- prioritize tactical/safety telemetry panels
- surface pending threats and confidence bands prominently
- reduce discretionary UI density
- keep normal workflows available where policy still allows

### Red posture UI behavior

- prioritize threat, defensive, and survivability telemetry first
- suppress or background non-critical workflows
- enforce unmistakable posture indicators across all console classes
- allow critical alerts and command outcomes to preempt lower-priority UI and voice output

## Authority matrix for posture commands (v0)

### Declare yellow

- allowed: duty command authority at required assurance
- optional: delegated tactical/security authority when policy permits

### Declare red

- allowed: command authority, or security authority when immediate threat criteria are met
- if automatic triggers fire with high confidence, system may auto-escalate to red and immediately notify command

### Clear red (to yellow)

- required: command authority at strongest assurance
- required: independent co-approval from command or security authority unless policy-defined immediate-clear exception applies
- required: rationale and incident linkage in metadata

### Clear yellow (to normal)

- required: command authority at strong assurance
- co-approval optional by default, required when unresolved incident flags exist

## Required posture command metadata

Every posture change request must include:

- posture command id
- actor identity and assurance tier
- source interface id and trust level
- requested transition (`Normal->Yellow`, `Yellow->Red`, etc)
- reason code and free-text rationale
- linked incident or trigger evidence ids
- co-approver identity when required
- timestamp

## Failure and partial-success behavior

- if declaration command validates but rollout to all interfaces is delayed, posture change is still authoritative at core and rollout completion is tracked as execution progress
- if required co-approval is missing, de-escalation request remains denied with explicit remediation
- if posture services are partitioned, central authoritative posture remains source of truth where reachable and isolated zones run conservative local posture floor (never lower than yellow when threat uncertainty is high)

## Audit requirements

For each posture transition, log:

- request details and policy rule ids used
- trigger evidence and confidence values
- who approved and from where
- decision outcome and effective transition time
- interface rollout completion and any lagging zones
- any overridden or denied associated commands during transition window

## Integration references

- `../authority/authorization.md`
- `../commands/lifecycle.md`
- `mode-transitions.md`
- `degraded-modes.md`
- `../interfaces/lcars.md`
