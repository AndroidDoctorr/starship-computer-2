# Override and Lockout Specification (v0)

## Purpose

Define how the system grants emergency or administrative exception authority while still preserving safety, traceability, and recoverability.

## Core principle

Override is not the absence of rules.  
Override is a higher-priority policy path with stricter audit and expiry requirements.

Lockout is the inverse control: temporarily or persistently restricting what can be done, where, and by whom.

## Override model

### Override classes

1. **Operational override**
   - bypasses routine workflow constraints to complete mission-critical actions

2. **Security override**
   - permits emergency containment actions during compromise or anomaly conditions

3. **Maintenance override**
   - grants temporary elevated permissions for diagnostics, repair, and recovery

4. **Administrative override**
   - broad authority reserved for high-trust identities and exceptional scenarios

### Required override metadata

- override id
- override class
- actor identity reference
- source interface id and trust level
- requested scope
- justification text
- expected duration and expiry
- optional co-approver identity
- timestamp

### Override constraints

- least privilege still applies to override scope
- high-risk command categories may require dual authorization
- override must auto-expire unless explicitly renewed
- policy can hard-block non-overridable command categories

## Lockout model

### Lockout scopes

- **function lockout**: block specific command categories
- **interface lockout**: disable one or more console/device classes
- **area lockout**: block control from a physical or logical zone
- **identity lockout**: suspend specific users, badges, or sessions
- **subsystem lockout**: isolate an entire domain for containment

### Lockout modes

1. **hard lockout**
   - no execution allowed except approved emergency break-glass commands

2. **soft lockout**
   - read-only or constrained actions still allowed

3. **conditional lockout**
   - lockout applies only under declared conditions (threat posture, fault state)

## Lockouts during network partition (v0 default)

Use a hybrid fail-closed/fail-open policy by command criticality and domain:

- **fail-closed for privileged, high-impact actions**
  - if global policy authority is unreachable, deny new high-risk privileged commands

- **fail-open within constrained local safety envelopes**
  - allow local safety-preserving and survivability commands using pre-authorized local policy cache

- **never fail-open into unrestricted admin authority**
  - partition must not become implicit broad override

Operationally:

1. local zone enters partition-constrained posture
2. privileged non-local actions are denied or queued
3. local life-safety/containment controls remain executable
4. on reconnect, reconcile queued/denied intents with authoritative policy log

### Lockout lifecycle

1. requested
2. validated
3. activated
4. reviewed
5. released or renewed
6. archived

All transitions must be logged with policy rule references.

## Conflict resolution rules

When multiple control signals apply:

1. non-overridable safety constraints
2. emergency containment lockouts
3. validated override grants
4. standard authorization policies

If a command is simultaneously allowed by override and denied by higher-priority safety rule, deny execution and return rationale.

## Break-glass path

For catastrophic scenarios, allow a tightly constrained emergency path with:

- explicit break-glass declaration
- mandatory reason capture
- mandatory post-incident review flag
- automatic short expiry
- maximum audit verbosity

## Timeout and recovery behavior

- every lockout and override requires explicit duration policy
- approaching expiry should generate warning events
- expiry should revert to baseline policy state automatically
- recovery actions should avoid uncontrolled privilege persistence

## Audit requirements

For each override or lockout event, record:

- actor and any co-approver
- source interface and session assurance level
- requested and effective scope
- policy/rule identifiers used in decision
- start, renew, revoke, and expiry timestamps
- affected commands and denied attempts
- incident linkage id when relevant

## Integration points

- `authorization.md` for policy evaluation model
- `control-transfer.md` for authority handoff interactions
- `../commands/lifecycle.md` for verification and execution hooks

## Open implementation notes

## Co-approval matrix (v0 defaults)

| Override class | Co-approval requirement | Default approver profile |
| --- | --- | --- |
| Operational override | Required for `C3`, optional for `C2` by policy | Department head or duty officer at A3 |
| Security override | Required | Security authority A3 plus command authority A3 |
| Maintenance override | Required when affecting containment/propulsion safeguards | Engineering authority A3 plus duty command A3 |
| Administrative override | Required for ship-wide or root-policy scope | Command authority A3 plus independent second command/security A3 |

Additional safeguards:

- co-approver cannot be same identity/session as requester
- co-approval should come from separate trusted interface where available
- approvals expire quickly and are bound to exact command hash/scope
