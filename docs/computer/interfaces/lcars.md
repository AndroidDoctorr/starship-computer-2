# LCARS System Model (v0)

This page defines LCARS as a ship-computer interaction system, not just a visual style.

Goal: model how interfaces are composed, governed, validated, and evolved under real operational constraints.

## What LCARS is in this repo

LCARS is a layered runtime that spans:

1. interaction language (visual and behavioral conventions)
2. workflow templates and task graphs
3. policy-aware capability gating
4. command schema binding and validation
5. adaptive rendering across console classes
6. audit and operator-feedback contracts

Consequence: a UI screen is an executable policy-and-workflow surface, not a static page.

## Design principles

- computer-first authority: UI never bypasses command verification
- deterministic command semantics across channels (touch, voice, API)
- least surprise under stress: critical interactions stay consistent
- progressive disclosure: show what matters for current mission posture
- graceful degradation: reduced capability should remain legible and safe
- auditability by default: command-capable controls are traceable

## Layered architecture

### 1) Interaction primitives layer

- standard controls, readouts, alerts, and operator-response elements
- strict interaction contracts for high-risk actions
- reusable state models (idle, armed, blocked, pending confirmation, executing, faulted)

### 2) Workflow template layer

- subsystem-specific flows (reactor diagnostic, helm course change, lockout control, etc)
- diagnostic depth selection (L1–L4) bound to Diagnostic Profiles — see `../operations/diagnostics.md`
- station profiles (bridge, engineering, tactical, handheld, wall panel)
- mission posture variants (normal, yellow alert, red alert, degraded mode)

### 3) Capability and policy layer

- consumes identity assurance, role, delegation, control-transfer scope, console trust
- returns capability sets: allowed, blocked, step-up required, dual-authorization required
- supports immediate lockout and posture-driven policy shifts

### 4) Command binding layer

- binds UI actions to command envelopes and parameter schemas
- enforces pre-submit validation, confirmation, and safety guardrails
- attaches required metadata for command/audit pipeline

### 5) Runtime composition and render layer

- assembles active workspace from templates + live state
- allocates screen real estate by urgency and operator role
- keeps local rendering synchronized to core policy/event stream

### 6) Telemetry, feedback, and audit layer

- maps command outcomes back into operator-visible state
- surfaces reasons for deny/challenge actions clearly
- records interaction path context for replay and forensic review

## LCARS runtime loop

Treat LCARS as a continuous loop:

1. acquire context (identity, station, posture, telemetry)
2. resolve capabilities and constraints
3. compose workspace and interaction states
4. accept operator input
5. normalize into command envelope
6. send to command lifecycle verification
7. display result, update local/global state
8. recompose on policy/telemetry changes

This loop runs continuously, not just on page load.

## Realistic UI progression model

LCARS maturity should progress in phases, similar to real large-scale UI ecosystems.

### Phase 1: static panels with shared style

- mostly fixed station screens
- limited dynamic behavior
- high implementation speed, low adaptability

### Phase 2: template-driven workflows

- shared templates for recurring operations
- consistent command binding and validation behavior
- lower operator retraining cost

### Phase 3: context-adaptive workspaces

- runtime composition by role, mission phase, and subsystem state
- stronger capability-aware rendering
- richer personalization within policy limits

### Phase 4: intent-aware orchestration

- system predicts likely next tasks and pre-stages workspace modules
- conservative by design: suggest, do not silently execute high-risk actions
- explicit operator control and audit visibility preserved

Current repo target is Phase 2 moving into Phase 3.

## Customization boundaries

Allow customization of ergonomics, not authority.

Customizable:

- layout density, pane placement, telemetry emphasis
- saved workspace presets and shortcut groups
- modality preferences (voice-first, touch-first, hybrid)

Not customizable:

- command safety constraints
- lockout/authorization outcomes
- required confirmations and audit fields

## Degraded and failover-aware UI behavior

When computer cores or networks degrade:

- preserve high-priority telemetry visibility first
- reduce interactive controls to safe subsets
- make degraded state explicit and persistent on-screen
- support command queueing where safe and deterministic
- keep operator context when switching active core authority

UI continuity requirement:

- failover must not make a command appear both failed and succeeded
- command status indicators must reconcile to a single authoritative result

## Testability and verification strategy

A valid LCARS implementation should be testable at three layers:

1. **contract tests**
   - control -> command schema bindings, validation rules, metadata presence

2. **policy composition tests**
   - visibility/enabled-state behavior under role/auth/lockout permutations

3. **operational scenario tests**
   - alert escalation, control transfer, degraded mode, and failover continuity

This prevents visual regressions from masking command-safety regressions.

## Integration references

- `../commands/lifecycle.md`
- `../authority/authorization.md`
- `../authority/control-transfer.md`
- `../architecture.md`
- `../../devices/consoles-and-io.md`
