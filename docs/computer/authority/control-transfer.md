# Control Transfer Specification (v0.1)

## Purpose

Define how active control authority moves between consoles and other I/O devices without losing safety, security, or context.

## Core principle

Control transfer changes **who can issue active commands from which interface context**.  
It does not bypass authorization, policy checks, or safety envelope constraints.

## Transfer types

1. **Operator-initiated transfer**
   - an authorized user requests transfer from one interface to another

2. **Supervisor-forced transfer**
   - higher-authority operator reassigns control from another station

3. **Automatic failover transfer**
   - system moves control when source interface becomes unavailable

4. **Temporary delegated transfer**
   - control granted for limited scope and time window

## Required preconditions

- source interface exists and is in valid session state
- target interface is registered and policy-eligible
- actor identity has transfer authority for requested scope
- target interface trust level meets command criticality
- no lockout policy blocks transfer path

## Minimum transfer payload

- transfer id
- transfer type
- actor identity reference
- source interface id and address
- target interface id and address
- scope of control being transferred
- duration or expiry policy
- reason text
- timestamp

## Scope model

Transfer scope must be explicit and can include:

- subsystem scope (for example `Navigation`)
- functional scope (for example helm course updates only)
- area scope (for example all security consoles on deck section)
- full station scope (rare, high-authority path)

Default behavior is least privilege.  
Do not grant broader authority than requested and approved.

## State machine (v0)

1. **Requested**
2. **Validated**
3. **Pending target acceptance** (optional by policy)
4. **Activated**
5. **Expired or revoked**
6. **Closed**

Each transition must emit an audit event.

## Acceptance modes

- **implicit acceptance**: transfer activates immediately after validation
- **explicit acceptance**: target operator must accept before activation
- **dual acceptance**: both source and target operators confirm transfer

Policy decides mode by command criticality and scope.

## Acceptance policy by subsystem (canonical defaults)

Use this matrix for **which domains default to explicit or dual target acceptance** before activation.  
Posture (for example red alert), degraded mode, and written orders can tighten acceptance upward; they should not relax it below these defaults without an auditable policy exception.

| Domain | Default acceptance mode | Notes |
| --- | --- | --- |
| Matter–antimatter reaction and containment (warp core) | explicit | Prevents silent takeover during intermix or containment-sensitive work |
| Primary propulsion (impulse and warp engage) | implicit in calm ops; explicit under flight-ops lock, hazard proximity, or autopilot engaged with collision safeguards | Mirrors how helm needs a “ready station” before the ship commits |
| Weapons: arming, targeting, and firing chains | explicit | Treat energy and torpedo paths the same at this policy layer |
| Transporter: pattern-buffer and matter-stream initiation | explicit | High irreversibility and cross-deck safety coupling |
| Life support: bulk atmospheric composition or pressure steps beyond survivability floor guard bands | explicit | Small, reversible tweaks can stay implicit if policy carves a narrow class |
| Security: ship-wide lockdown root, brig containment overrides, sensitive-compartment master access | explicit | Often paired with dual acceptance when scope is ship-wide |
| Computer: command-root, live policy/compiler changes, audit integrity controls | dual | Same spirit as dual authorization for catastrophic classes elsewhere |

Everything not listed defaults to **implicit acceptance** when criticality and scope remain routine (same department, same assurance tier).  
**Supervisor-forced** and **automatic-failover** transfers may bypass target acceptance only where policy explicitly allows (for example fail-over to the next eligible ops station), and must still emit high-visibility alerts.

## Transferred state bundle

To keep continuity, auditability, and a consistent LCARS mental model, divide transferred state into tiers.  
Not everything follows the operator; some items stay bound to hardware or must be re-proven on the target.

### Always transfer (authority and execution continuity)

- active **transfer id**, type, requested versus approved **scope**, duration or expiry, and delegation chain references
- **command queue ownership** for in-scope pending work (ordered ids and preemption markers)
- **effective criticality ceiling** granted to the session for that scope (not broader than policy allows)
- **in-progress operation handles** for long-running subsystem tasks (autopilot modes, alignment sequences, staged commits) so the target can observe and safely complete or abort within policy
- **alert posture subscriptions** relevant to the station role (so the relieving officer does not miss the same warnings)

### Transfer when the target supports it (workspace continuity)

- LCARS **workspace layout**: panel stack, pinned workflows, drill-down navigation context within the granted scope
- **filter and sort state** for tactical and engineering views (threat boards, power graphs) scoped to transferred duties
- **draft command buffers** that have not yet entered verification (optional policy: strip drafts that mention out-of-scope targets)

### Never transfer as a blind handoff (re-verify or rebuild on target)

- raw **credential artifacts** beyond the session binding expected on the new interface (target must meet trust and assurance on its own)
- **private secure notes** or off-scope buffers unrelated to the transfer scope
- **device-local trust elevation** gained through physical maintenance ports or out-of-band keys

### UI consistency rule

The target should render a short **handoff banner**: who transferred, what scope, what acceptance path was used, and any **re-confirmation** still required for high-risk pending items.

## Command continuity rules

When transfer activates:

- active command queue ownership moves to target context
- pending high-risk commands may require re-confirmation
- in-progress critical operations continue under current safety guardrails
- command history remains globally visible for audit-authorized users

## Revocation and timeout

Transfers can end by:

- explicit revocation
- expiry timeout
- source or target interface trust downgrade
- policy change or emergency lockout

On end, authority returns to a policy-defined fallback context.

## Re-delegation and authority chains

Goal: avoid **privilege fog** where no one is sure who can act, and block **delegate laundering** where temporary access becomes a chain of unofficial relays.

### Default rule

**Temporary delegated transfer** is **not** automatically further delegatable. The delegate receives act-now authority for the approved scope and window, not “transfer rights” unless those rights were explicitly included and justified.

### Operator-initiated transfer from a delegate

If the current holder received control through delegation, they may initiate a new transfer **only if**:

- their **standing role** independently authorizes transfer for that scope (delegation alone is insufficient), or
- the **original delegator** (or a supervisor path) issues a fresh transfer request that names the new target

Otherwise the delegate must **return** control, revoke, or escalate to a supervisor-forced transfer.

### Supervisor-forced and automatic failover

These paths are not “delegation chaining” in the policy sense. They are explicit computer-mediated reassignment events. They may move authority multiple times in succession, each with full audit and scope checks.

### Narrowing and widening

Any follow-on transfer may **narrow** scope freely when policy allows. **Widening** scope requires a new authorization evaluation, not implicit inheritance from the prior transfer.

## Failure behavior

If transfer activation fails:

- system must keep authority with current valid holder
- emit actionable failure reason to requester
- suggest remediation when possible (reauth, target unlock, trust recovery)

If both source and target fail during transition:

- invoke emergency fallback route defined by subsystem policy
- preserve no-command-lost guarantee for auditable queue state

## Audit requirements

Log at minimum:

- who initiated transfer
- from where and to where
- requested scope and final approved scope
- validation result and policy rule id
- activation and end timestamps
- all overrides or exceptional handling

## Implementation notes

- Represent target acceptance as a **session-anchored authorization event** that references the pending transfer id (not a separate command execution). It still emits the same audit fields as a command outcome.
- **Canonical fallback contexts** remain per subsystem policy: define them in each domain’s ops doc; engineering default is “nearest eligible primary station with intact assurance,” then **supervisor-forced** if contention persists.
