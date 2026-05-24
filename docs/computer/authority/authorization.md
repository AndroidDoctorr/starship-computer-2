# Authorization and Control (v0)

## Security model

Authorization is evaluated on more than user role alone.  
Each decision can include:

- identity strength (logged in, badge, biometric, or equivalent)
- user role and delegated authorities
- source console/device trust level
- target function criticality
- area or subsystem security posture

## Identity assurance model (multi-signal)

Treat authentication as continuous identity assurance, not a one-time login.

The computer maintains a rolling identity confidence estimate using concurrent signals:

- visual recognition from nearby sensors and console cameras
- biometric signature tracking (for example cardio-respiratory and gait-like profile where available)
- fingerprint or palm contact confirmation on console surfaces
- communicator presence and cryptographic challenge response
- voiceprint and spoken passphrase for voice-driven paths
- typed passphrase fallback for silent or noisy environments
- location continuity checks against expected travel events

No single signal is considered authoritative for high-risk actions.

## Signal classes and practical use

### 1) Presence and physical continuity

- local sensor fusion estimates who is physically present at an interface
- confidence is reduced if only remote or low-quality sensors are available
- confidence increases when multiple independent local sensors agree

### 2) Console-contact biometrics

- console touch surfaces collect fingerprint or palm signatures when the operator is actively interacting
- contact signatures bind the command stream to a physically present user
- absent contact evidence is tolerated for low-risk read actions, but not for critical command paths

### 3) Voice assurance

- voice commands include voiceprint matching and optional spoken passphrase
- when ambient noise or signal quality is poor, the system requests alternate factors
- voice-only authentication is insufficient for critical command classes

### 4) Communicator as possession factor

- assigned communicator acts as a physical token device
- communicator periodically performs low-latency cryptographic proof-of-possession
- token confidence is reduced when communicator location diverges from claimed operator location
- token-only approval is never enough for high-risk actions

### 5) Knowledge fallback

- typed passphrase challenge is available when biometrics are degraded or sensors are damaged
- challenge prompts should be short-lived, one-time, and context-bound
- repeated fallback use triggers additional scrutiny and alerting

## Location and movement plausibility checks

Identity state includes a movement model, not just factor checks.

The computer should reject or challenge identity continuity when location changes are implausible:

- sudden deck-to-deck jump without transporter event
- rapid zone transition without turbolift, corridor traversal, or authorized shuttle movement
- command attempts from two distant interfaces inside a physically impossible interval

Expected travel events that can legitimize discontinuous location updates:

- transporter arrival/departure logs
- turbolift entry and exit telemetry (see `../../systems/groups/command-security/turbolifts-and-corridor-routing.md`)
- shuttlecraft docking and hatch transition events
- authorized maintenance transit events (for example Jefferies tube access logging)

Locating **products**, retention, and emergency override modes are cataloged in `../../systems/groups/sensors/personnel-locating-and-privacy.md`—authorization consumes them conservatively; it does not enable raw corridor video by default.

When plausibility fails, active sessions should be down-scoped to safe read-only posture until re-verification succeeds.

## Access scopes

Policies can apply at multiple scopes:

- ship-wide
- subsystem (for example navigation, life support)
- area/zone (for example deck/section)
- device group
- specific device
- specific function on a device

## Command criticality determination model (v0)

Critical vs non-critical is determined by policy classification, not operator rank alone.

Use a two-stage model:

1. **base criticality class** from command taxonomy
2. **context escalation or de-escalation** from live operational state

### Base criticality classes

Assign each command type to a default class in policy:

- **C0 informational**: read-only queries and passive views
- **C1 routine operational**: normal mission operations with bounded local impact
- **C2 high-risk operational**: actions that can disrupt mission domains or require strong safeguards
- **C3 critical safety/security**: actions that can directly affect ship survival, containment, or irreversible security posture

### Context factors that modify class

Starting from base class, adjust class using live factors:

- current subsystem health and fault posture
- alert state and declared threat posture
- whether command affects safety-critical loads or containment boundaries
- blast radius (single device vs area vs subsystem vs ship-wide)
- reversibility and recovery cost
- concurrent lockouts, overrides, or degraded compute/network state
- source interface trust level and control-transfer context

A command can be escalated to a stricter class if context risk rises.

### Determination pipeline

1. normalize command and resolve target scope
2. lookup base class from policy catalog
3. apply context modifiers and conflict rules
4. derive effective class (`C0` to `C3`)
5. map effective class to required auth, confirmation, and execution constraints

### Class-to-control mapping (default)

- `C0`: baseline session context, read access policy checks
- `C1`: authenticated session, standard authorization checks
- `C2`: stronger assurance (typically A2), trusted interface requirements, explicit confirmation
- `C3`: highest assurance (A3), strict interface trust, dual authorization where policy requires, enhanced audit verbosity

### Non-overridable boundary

Some `C3` command categories should remain non-overridable even for admins unless break-glass policy explicitly allows a constrained path.

These categories are policy-defined and must be explicit.

Default non-overridable categories (v0):

1. **containment integrity hard-limits**
   - commands that disable final-layer reactor/antimatter containment protections

2. **life-support survivability floor**
   - commands that intentionally reduce atmosphere, pressure, or thermal controls below survivable minimums

3. **core command-audit integrity**
   - commands that disable authoritative command logging, tamper evidence, or sequence integrity controls

4. **identity/policy root compromise actions**
   - commands that remove all critical auth requirements or erase root trust anchors

Break-glass can permit only narrowly scoped emergency actions and never broad disablement of these boundaries.

## Identity assurance levels

Policies should consume a normalized assurance tier instead of raw factor count.

Example tiering:

1. **A0: contextual presence only**
   - passive confidence from location/context
   - suitable for low-risk read access

2. **A1: single active factor plus presence**
   - one active proof (for example communicator or console biometric)
   - suitable for routine operational commands

3. **A2: multi-factor local assurance**
   - at least two independent active factors, with one local physical factor
   - required for high-risk subsystem control

4. **A3: critical assured control**
   - strong multi-factor evidence, plus continuity and trusted-interface checks
   - required for critical commands and administrative override initiation

Tier thresholds should be raised automatically under elevated threat posture or active anomaly conditions.

## Administrative override

High-authority operators can override most restrictions, but not silently.

Required behavior:

- explicit override declaration in command metadata
- optional multi-party confirmation for sensitive classes of command
- full audit event with actor, reason, scope, and duration
- automatic expiry or revocation path

## Lockout controls

The system can lock:

- functionality (for example replicator production commands)
- interfaces (specific console classes)
- locations (all consoles in a secured area)
- identities (temporary account or badge suspension)

Lockouts should support immediate response and planned windows.

## Step-up authentication

Higher-risk actions require stronger identity checks than low-risk actions.

Example progression:

1. local low-risk actions: contextual presence with baseline session evidence
2. moderate-risk actions: active user session with at least A1 assurance
3. high-risk actions: A2 assurance on trusted interface plus recent continuity pass
4. critical actions: A3 assurance plus dual authorization where policy requires

## Dual authorization policy (v0 defaults)

Dual authorization is required for command classes that can cause ship-level irreversible or catastrophic outcomes, even when requested by admins.

Default required dual-auth categories:

1. **reactor and containment**
   - core scram bypass
   - containment safeties suppression
   - antimatter transfer route overrides outside normal envelope

2. **propulsion and navigation risk**
   - high-risk warp envelope overrides in degraded states
   - collision-risking navigational actions that disable protective constraints

3. **life-support and habitat critical controls**
   - global life-support floor changes
   - multi-zone habitat isolation that impacts survival posture

4. **security and command authority**
   - ship-wide lockout of command interfaces
   - broad policy-root changes affecting authorization guarantees

5. **mass-impact mission payload actions**
   - any command capable of causing ship-wide irreversible physical effects

Default dual-auth pairing rule:

- requester must be A3 on trusted interface
- co-approver must be independent A3 session, distinct physical interface/zone where feasible
- both approvals must occur within short time window and same command hash

## Continuous session validation

Session assurance must be re-evaluated continuously during operation.

Triggers for immediate re-check:

- identity confidence drop below policy threshold
- communicator token loss or spoof suspicion
- abrupt location plausibility failure
- console handoff, control transfer, or trust downgrade
- command class escalation (for example routine navigation to propulsion override)

If re-check fails:

- pause or deny pending high-risk commands
- down-scope to least-privilege capabilities
- request re-authentication with strongest available local factors
- emit security and audit events with explicit remediation guidance

## Policy outcome contract

For each authorization decision, return:

- decision: allow or deny
- policy rule identifier
- rationale text for operator feedback
- required remediation (if denied)
- effective assurance tier and missing factors (if step-up is required)
